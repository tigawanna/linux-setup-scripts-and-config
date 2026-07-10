# Linux Setup Scripts and Config

Personal scripts and configuration snippets for bootstrapping Linux machines, VPS deployments, and dev environments.

## Directory layout

| Directory | Purpose |
|-----------|---------|
| [`install/`](install/) | One-off installers for languages, runtimes, and tools |
| [`postgres/`](postgres/) | PostgreSQL setup from PGDG |
| [`pocketbase/`](pocketbase/) | PocketBase deployment and systemd services |
| [`reverse-proxy/`](reverse-proxy/) | HAProxy, Nginx, and SSL config references |
| [`rsync/`](rsync/) | Sync local project ↔ remote VPS |
| [`shell/`](shell/) | Bash and Fish shell config backups |
| [`windows/`](windows/) | Windows Terminal settings |
| [`docs/`](docs/) | Longer-form setup guides |

---

## Install scripts

Run from the repo root or `cd` into `install/` first. Most scripts need `sudo`.

| Script | Description |
|--------|-------------|
| [`install/basics`](install/basics) | Full dev machine bootstrap: curl, git, SQLite, **PostgreSQL 19**, pgAdmin, Podman/Docker, NVM/Node, Bun, Deno, Fly CLI, Go, Fish, oh-my-fish, fisher |
| [`install/go`](install/go) | Install Go to `/usr/local/go` (version pinned in script) |
| [`install/zed`](install/zed) | Install Zed editor to `~/.local` |
| [`install/docker.sh`](install/docker.sh) | Docker CE from official Docker apt repo |
| [`install/gcloud.sh`](install/gcloud.sh) | Google Cloud CLI |
| [`install/caddy.sh`](install/caddy.sh) | Caddy reverse proxy |
| [`install/mailpit.sh`](install/mailpit.sh) | Mailpit SMTP catcher → `~/.local/bin` |
| [`install/seaweedfs.sh`](install/seaweedfs.sh) | SeaweedFS `weed` binary → `~/.local/bin` |

### Version pins (`install/basics`)

| Variable | Current |
|----------|---------|
| `GO_VER` | 1.25.6 |
| `NODE_VER` | 25.4.0 |
| `PG_VER` | 19 |

---

## PostgreSQL

Installs [PostgreSQL 19](https://www.postgresql.org/) from the [PGDG apt repository](https://www.postgresql.org/download/linux/ubuntu/).

| Script | Description |
|--------|-------------|
| [`postgres/install.sh`](postgres/install.sh) | Add PGDG repo and install `postgresql-19` + `postgresql-client-19` |
| [`postgres/create-user.sh`](postgres/create-user.sh) | Create superuser `allemps`, database, and sample table (interactive — review before running) |

After install, set the `postgres` superuser password:

```sh
sudo -u postgres psql -c "\password postgres"
```

> **Note:** PostgreSQL 19 reached beta in mid-2026; GA is expected around September 2026. If `postgresql-19` is not yet in PGDG for your distro, use `postgresql-18` or the generic `postgresql` metapackage until packages are available.

---

## PocketBase

| File | Description |
|------|-------------|
| [`pocketbase/install.sh`](pocketbase/install.sh) | Download PocketBase, create systemd service, configure Caddy subdomain (`moots.tigawanna.vip`) |
| [`pocketbase/pocketbase.service`](pocketbase/pocketbase.service) | Reference systemd unit for `/home/ubuntu/pb` |
| [`pocketbase/update-moots-service.sh`](pocketbase/update-moots-service.sh) | Rewrite and restart `moots-pocketbase.service` |

---

## Reverse proxy

Reference configs — copy or adapt to `/etc/haproxy/`, `/etc/nginx/`, or `/etc/caddy/`.

| File | Description |
|------|-------------|
| [`reverse-proxy/haproxy.cfg`](reverse-proxy/haproxy.cfg) | HAProxy frontend with TLS, Let's Encrypt backend, round-robin web servers |
| [`reverse-proxy/haproxy-ssl.sh`](reverse-proxy/haproxy-ssl.sh) | Combine Let's Encrypt certs for HAProxy PEM bundle and reload |
| [`reverse-proxy/nginx.conf`](reverse-proxy/nginx.conf) | Nginx main config + site blocks for mech/emps subdomains |

Install Caddy via [`install/caddy.sh`](install/caddy.sh).

---

## Rsync (local ↔ VPS)

Requires `oracle-vm` SSH host alias in `~/.ssh/config`.

| Script | Direction |
|--------|-----------|
| [`rsync/sync-up.sh`](rsync/sync-up.sh) | Local `./` → `oracle-vm:~/moots/` |
| [`rsync/sync-down.sh`](rsync/sync-down.sh) | `oracle-vm:~/moots/` → local `./` |

Both exclude `.git`, `node_modules`, logs, `.env.local`, `dist`, and `build`. `sync-up` also excludes `pocketbase`.

---

## Shell configs

Backups of personal shell setup — copy snippets into `~/.bashrc` or `~/.config/fish/config.fish`.

| File | Target |
|------|--------|
| [`shell/local-bashrc`](shell/local-bashrc) | Local machine bash |
| [`shell/local-fish-config`](shell/local-fish-config) | Local machine fish |
| [`shell/pop-os-bashrc`](shell/pop-os-bashrc) | Pop!_OS bash |
| [`shell/pop-os-fish-config`](shell/pop-os-fish-config) | Pop!_OS fish |
| [`shell/recent-popos`](shell/recent-popos) | Recent Pop!_OS bash additions (NVM, Bun, Go, Deno, pnpm) |

---

## Windows

| File | Description |
|------|-------------|
| [`windows/windows_terminal_settings.json`](windows/windows_terminal_settings.json) | Windows Terminal profile and keybinding backup |

---

## Docs

| File | Description |
|------|-------------|
| [`docs/setup-vps.md`](docs/setup-vps.md) | VPS hardening (users, SSH, UFW), Docker Compose with Traefik/Watchtower example |
