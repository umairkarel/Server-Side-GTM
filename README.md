# GTM Server

Standalone Docker Compose setup for running a single-tenant Google Tag Manager server-side container. Exposes the GTM server and preview server behind Traefik with automatic TLS.

> **Note:** In the full platform stack, GTM containers are provisioned and managed automatically by the [Provisioning API](../provisioning-api/README.md). This submodule is the underlying container definition — useful for manual single-client deployments or development without the full provisioning stack.

---

## Overview

Each deployment runs two containers from the [Google Cloud Tagging image](https://developers.google.com/tag-platform/tag-manager/server-side/deployment):

| Container | Role | URL |
|---|---|---|
| `gtm-server-{CLIENT_NAME}` | Processes tag events, runs tag execution | `https://{CLIENT_NAME}.{BASE_DOMAIN}` |
| `gtm-preview-{CLIENT_NAME}` | GTM preview / debug mode | `https://preview-{CLIENT_NAME}.{BASE_DOMAIN}` |

Traefik routes traffic to each container by hostname and handles TLS via Cloudflare DNS challenge.

---

## Prerequisites

- Docker Engine 24+ with Docker Compose v2
- The main stack running (`docker compose up -d` from repository root) (external `traefik_public` and `gtm_internal` networks must exist)
- A GTM workspace Container Config string (base64-encoded, from your GTM container settings)

---

## Setup

### 1. Create a client env file

Copy the sample and fill in your values:

```bash
cp client_envs/client.sample.env client_envs/myclient.env
```

```env
# client_envs/myclient.env

# Base64-encoded GTM container config from:
# GTM → Admin → Container Settings → "Set up server-side tagging"
CONTAINER_CONFIG=<base64-encoded-config-string>

# Subdomain prefix — container will be reachable at {CLIENT_NAME}.{BASE_DOMAIN}
CLIENT_NAME=myclient

# Root domain (must match what Traefik is configured with)
BASE_DOMAIN=yourdomain.com
```

### 2. Start Traefik first

The external networks (`traefik_public`, `gtm_internal`) must exist before starting the GTM containers. Start the Traefik stack from the repository root if it isn't already running:

```bash
# From repository root
docker compose up -d traefik
```

> **Note:** When running the full stack (`docker compose up -d` from the repository root), Traefik is already included and started automatically.

### 3. Start the GTM containers

```bash
docker compose --env-file client_envs/myclient.env up -d
```

The server will be available at `https://myclient.yourdomain.com` once the health check passes (30–60 seconds on first start while the GTM workspace loads).

### 4. Verify

```bash
# Check container status
docker compose --env-file client_envs/myclient.env ps

# Check health
curl https://myclient.yourdomain.com/healthz
# → {"status":"ok"}

# Check GTM debug/preview endpoint
curl https://preview-myclient.yourdomain.com/gtm/debug
```

---

## Running Multiple Clients

Each client needs its own env file and its own `docker compose` invocation with a unique project name to avoid container name conflicts:

```bash
docker compose -p client-acme --env-file client_envs/acme.env up -d
docker compose -p client-beta --env-file client_envs/beta.env up -d
```

> For managing many clients, use the [Provisioning API](../provisioning-api/README.md) instead — it handles container naming, DNS, and Traefik config automatically.

---

## Stopping a Client

```bash
docker compose --env-file client_envs/myclient.env down
```

To also remove volumes (none used, but for completeness):

```bash
docker compose --env-file client_envs/myclient.env down -v
```

---

## Configuration Reference

### Environment Variables

| Variable | Required | Description |
|---|---|---|
| `CONTAINER_CONFIG` | Yes | Base64-encoded GTM workspace config. Obtain from GTM → Admin → Container Settings → Server-side tagging setup. |
| `CLIENT_NAME` | Yes | Used as the container name prefix and subdomain. Lowercase letters, digits, and hyphens only. |
| `BASE_DOMAIN` | Yes | Root domain. The GTM server will be at `{CLIENT_NAME}.{BASE_DOMAIN}`. Must match the Traefik wildcard certificate domain. |

### Container Config

`CONTAINER_CONFIG` is a base64-encoded query string that GTM uses to identify your workspace. To get it:

1. Open [Google Tag Manager](https://tagmanager.google.com)
2. Go to **Admin → Container Settings**
3. Under **Server-side tagging**, find the **Container config** string
4. It looks like: `ZW52PTEmaWQ9R1RNLVhYWFhYWA==`

The server container uses this config to pull your GTM workspace. The preview container uses the same config but runs in preview mode (`RUN_AS_PREVIEW_SERVER=true`).

### Preview Server URL

The GTM server needs to know where the preview server lives so the GTM UI can connect to it. This is set automatically from `CLIENT_NAME` and `BASE_DOMAIN`:

```
PREVIEW_SERVER_URL=https://preview-{CLIENT_NAME}.{BASE_DOMAIN}
```

In production (via Traefik), this URL must be HTTPS. In local development with a sidecar, the provisioning API configures this differently — see the [provisioning-api docs](../provisioning-api/README.md).

---

## Resource Limits

| Container | CPU Limit | Memory Limit | CPU Reserved | Memory Reserved |
|---|---|---|---|---|
| GTM Server | 1.0 vCPU | 512 MB | 0.25 vCPU | 128 MB |
| GTM Preview | 0.5 vCPU | 256 MB | 0.1 vCPU | 64 MB |

GTM workspaces vary significantly in memory usage depending on the number of tags and variables. Monitor with `docker stats` during initial setup and adjust limits in `docker-compose.yml` as needed.

---

## Health Checks

Both containers expose `/healthz` on port 8080. Docker polls this endpoint every 30 seconds (3 retries, 10s timeout, 30s start period).

```bash
# Check directly
curl http://localhost:8080/healthz

# Check via Traefik (production)
curl https://myclient.yourdomain.com/healthz
```

Container health status is visible in `docker ps`:
```
gtm-server-myclient   Up 2 hours (healthy)
gtm-preview-myclient  Up 2 hours (healthy)
```

---

## Networks

This compose file uses two **external** Docker networks that must already exist:

| Network | Purpose |
|---|---|
| `traefik_public` | Traefik routes inbound requests to containers on this network |
| `gtm_internal` | Internal network connecting server and preview containers (isolated from external traffic) |

These networks are created by the root `docker compose up` or can be created manually:

```bash
docker network create traefik_public
docker network create --internal gtm_internal
```

---

## Local Development

For local development, the root `docker-compose.yml` already includes Traefik with local mkcert certs configured for `*.localtest.me`. Simply run `docker compose up -d` from the repository root — no separate Traefik setup needed.

The `traefik/` subdirectory in this directory is not used when running the full stack. It provides a standalone Traefik setup only for manual single-client deployments outside the full platform:

```bash
# Standalone local Traefik (only for manual single-client use)
docker compose -f traefik/docker-compose.yml up -d

# Start GTM containers
docker compose --env-file client_envs/myclient.env up -d
```

---

## Relationship to the Provisioning API

In the full platform, the Provisioning API manages the GTM container lifecycle automatically. The API:

1. Starts containers equivalent to this docker-compose setup (using the Docker SDK directly)
2. Uses more robust container names (`gtm-server-{subdomain}`, `gtm-preview-{subdomain}`)
3. Writes Traefik config files instead of relying on Docker label discovery
4. Monitors container health via Docker event stream
5. Handles DNS, TLS, and config atomically with rollback on failure

This submodule is useful for:
- Understanding the base container setup
- Quick manual deployments without the full provisioning stack
- Development and debugging at the container level
