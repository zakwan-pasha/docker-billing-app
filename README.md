# Docker Billing Web Application

A Docker-based, mobile-friendly billing application with staff login and automated PDF bill delivery over WhatsApp.

## What it does
- Staff authentication
- Mobile-friendly billing interface
- Automatically generates PDF bills and sends them via WhatsApp

## Tech stack
- Docker and Docker Compose
- VPS hosting
- Cloudflare (DNS, HTTPS)
- WhatsApp integration

## Setup overview
1. Install Docker and Docker Compose on the VPS.
2. Add your own configuration values and secrets.
3. Run `docker compose up -d`.
4. Point your domain to the VPS using Cloudflare DNS and enable HTTPS.

## Notes
- No real customer or billing data is included.
- Secrets are kept out of the repository.
