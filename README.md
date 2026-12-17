# Alby Hub with LND (Docker Compose)

A standalone Compose deployment for a fresh Alby Hub instance configured to use
an existing LND node on a shared Docker network. This repository deploys the
upstream image `ghcr.io/getalby/hub`; it does not build or redistribute the
Alby Hub application.

## Upstream and licensing

Alby Hub is developed and published by GetAlby:
[github.com/getAlby/hub](https://github.com/getAlby/hub). The deployment
configuration and documentation in this repository are Copyright (c) 2026
Sven Hotzkow and licensed under the PolyForm Noncommercial License 1.0.0 in `LICENSE`. The upstream image and
application retain their own copyright and license; see GetAlby's project for
those terms.

## Configure

1. Ensure the LND container and this service share an existing Docker network.
2. Copy `.env.example` to `.env`.
3. Set `LND_DATA_DIR` to the host directory containing LND's TLS certificate
   and macaroon. Confirm the macaroon path for the LND network in use.
4. Set a private `SETUP_CODE` in `.env`; never commit `.env`, Hub data,
   macaroons, wallet material, or backup files.
5. Set `ALBYHUB_BIND_ADDRESS` to the intended private host address. The
   default is loopback-only; do not expose the unauthenticated setup or Hub
   interface to the public Internet.
6. Create/select the external Docker network named by
   `BITCOIN_DOCKER_NETWORK`, then start:

```sh
cp .env.example .env
# Edit .env locally before starting.
docker compose -f compose.yml up -d
```

The Hub's persistent state is stored under `ALBYHUB_DATA_DIR`; LND data is
mounted read-only. Back up Hub state securely and separately from this
repository. Review GetAlby's current documentation before upgrading the
`latest` image tag in production.

## Scope

This repository contains only the Alby Hub deployment wrapper. It does not
contain LND itself, the Firetrap dashboard, or production secrets.
