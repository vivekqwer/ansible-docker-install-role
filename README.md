# Ansible Docker Install Role
> Reusable Ansible role to install Docker Engine + Compose across a Linux fleet, manage the docker group, and enable the service idempotently.

## 📌 Overview
This project provides a production-style Ansible role (`docker`) that installs and configures Docker CE across a fleet of hosts. It supports both Debian/Ubuntu and RedHat-family distributions, installs the official Docker packages (engine, CLI, containerd, buildx and compose plugins), deploys a managed `/etc/docker/daemon.json`, ensures the service is enabled and started, adds specified users to the `docker` group, and optionally installs the standalone `docker-compose` binary. All tasks are idempotent and use Fully Qualified Collection Names (`ansible.builtin.*`).

## 🏗️ Architecture
![Architecture](architecture.svg)

## 🛠️ Tech Stack
- Ansible (FQCN modules, roles, handlers, Jinja2 templates)
- Docker CE (docker-ce, docker-ce-cli, containerd.io, buildx & compose plugins)
- docker-compose standalone binary (GitHub releases)
- Debian/Ubuntu (APT) and RedHat/CentOS/Rocky (YUM) support
- SSH transport, INI inventory

## ✅ Prerequisites
- Ansible 2.12+ installed on the control node
- SSH access to all hosts in the `dockerhosts` group with a sudo-capable user
- Python 3 present on managed hosts
- Outbound internet access on managed hosts (Docker repos + GitHub releases)
- Update `inventory.ini` with real host IPs and the correct `ansible_user`

## 🚀 How to Run
Validate playbook syntax:
```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
```

Verify connectivity to the fleet:
```bash
ansible dockerhosts -m ping
```

Dry run (no changes applied):
```bash
ansible-playbook -i inventory.ini playbook.yml --check
```

Apply the role to the fleet:
```bash
ansible-playbook -i inventory.ini playbook.yml
```

## 💡 Skills Demonstrated
- Authoring reusable Ansible roles with `defaults`, `tasks`, `handlers`, and `templates`
- Cross-distribution logic using `when: ansible_os_family` and `block`
- Idempotent package, repository, service, group, and user management
- Secure APT keyring handling (`/etc/apt/keyrings/docker.asc`) and signed repos
- Jinja2 templating of `daemon.json` via `to_nice_json`
- Handlers and `notify` for service restarts on config change
- Verification with registered command output and `debug`

---
**Author:** Vivek Pandey (Cloud/DevOps Engineer)
