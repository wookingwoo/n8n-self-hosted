# n8n Self-Hosted with Docker Compose

This repository contains the configuration to self-host n8n using Docker Compose and Traefik for automatic SSL/TLS termination.

## Prerequisites

- Docker and Docker Compose installed on your server.
- A valid domain name pointed to your server's IP address (A record).

## Setup

1.  **Configure Environment Variables**:
    Copy the example environment file to `.env`:
    ```bash
    cp .env.example .env
    ```
    Open the `.env` file and update the following variables with your own values:
    - `DOMAIN_NAME`: Your domain (e.g., `example.com`)
    - `SUBDOMAIN`: Your subdomain (e.g., `n8n`)
    - `SSL_EMAIL`: Your email address for Let's Encrypt certificates.
    - `GENERIC_TIMEZONE`: Your timezone (default is `Asia/Seoul`).

2.  **Create Local Files Directory**:
    Create a directory for local file storage (optional but recommended):
    ```bash
    mkdir local-files
    chown 1000:1000 local-files
    ```

3.  **Start Services**:
    Run the following command to start n8n and Traefik:
    ```bash
    docker compose up -d
    ```

4.  **Access n8n**:
    Open your browser and navigate to `https://n8n.example.com` (replace with your actual domain).

## Directories

- `./local-files`: Mounted to `/files` in the n8n container. Use this to read/write files from the host.

## Troubleshooting

- If the container is restarting, check the logs:
  ```bash
  docker compose logs -f
  ```
- Ensure ports 80 and 443 are open on your firewall.
