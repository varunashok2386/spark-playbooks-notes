# NemoClaw on DGX Spark (local Ollama inference)

> Run [NemoClaw](https://github.com/NVIDIA/NemoClaw) with OpenShell and a **local Ollama** endpoint on Spark.

## Overview

This guide summarizes the steps to install NemoClaw, use **local inference** via **Ollama** (not NVIDIA cloud APIs), and query the agent from the sandbox.

**References:** [NemoClaw README](https://github.com/NVIDIA/NemoClaw), [Spark install notes](https://github.com/NVIDIA/NemoClaw/blob/main/spark-install.md).

---

## 1. Host prerequisites

- **Ubuntu** 22.04+ (Spark ships 24.04), **Docker** running, your user in the **`docker`** group.
- **OpenShell CLI** (required for NemoClaw):

  ```bash
  curl -LsSf https://raw.githubusercontent.com/NVIDIA/OpenShell/main/install.sh | sh
  export PATH="$HOME/.local/bin:$PATH"
  ```

- **Spark-specific Docker / cgroup fix** (run once; requires `sudo`):

  ```bash
  cd ~/.nemoclaw/source
  sudo ./scripts/setup-spark.sh
  ```

  Or clone [NemoClaw](https://github.com/NVIDIA/NemoClaw.git), `cd` into it, then run `sudo ./scripts/setup-spark.sh`.

  Log out and back in (or `newgrp docker`) if the script adds you to the `docker` group.

---

## 2. Ports

OpenShell needs:

- **8080** — gateway  
- **18789** — NemoClaw dashboard  

Stop or remap any other service (for example a Docker `api-gateway` on **8080**) before onboarding.

---

## 3. Install NemoClaw

```bash
curl -fsSL https://www.nvidia.com/nemoclaw.sh | bash
```

Ensure **Node.js** and **`nemoclaw`** are on your `PATH` (the installer may use **nvm** — `source ~/.nvm/nvm.sh`).

---

## 4. Local Ollama (local inference endpoint)

1. **Install Ollama**

   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```

2. **(Optional)** Verify GPU access, for example:

   ```bash
   docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi
   ```

3. **Pull a model** (choose a tag that fits your memory):

   ```bash
   ollama pull nemotron-3-super:120b
   ```

4. **Expose Ollama to the NemoClaw sandbox** — the sandbox cannot use `127.0.0.1` on the host; bind Ollama on all interfaces:

   ```bash
   sudo mkdir -p /etc/systemd/system/ollama.service.d
   printf '[Service]\nEnvironment="OLLAMA_HOST=0.0.0.0"\n' | sudo tee /etc/systemd/system/ollama.service.d/override.conf
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   ```

   **Security:** `OLLAMA_HOST=0.0.0.0` exposes port **11434** on the network. On untrusted networks, restrict with a host firewall (`ufw`, `iptables`, etc.).

---

## 5. Onboard NemoClaw

```bash
export PATH="$HOME/.local/bin:$PATH"
source ~/.nvm/nvm.sh
nemoclaw onboard
```

- Complete preflight (Docker, OpenShell, ports, GPU).
- At **Inference**, choose **Local Ollama** and select your model.
- Set a **sandbox name** (for example `nemoclaw-agent`).

---

## 6. Run queries (OpenClaw inside the sandbox)

**On the host:**

```bash
nemoclaw nemoclaw-agent connect
```

Use your actual sandbox name instead of `nemoclaw-agent` if different.

**Inside the sandbox:**

```bash
openclaw tui
```

Or one-shot:

```bash
openclaw agent --agent main --local -m "Your prompt" --session-id test
```

**Check inference routing (inside sandbox):**

```bash
curl -sf https://inference.local/v1/models
```

**On the host:**

```bash
nemoclaw nemoclaw-agent status
nemoclaw nemoclaw-agent logs --follow
```

---

## Mental checklist

Spark Docker/cgroup fixed → OpenShell installed → ports **8080** / **18789** free → Ollama installed + model pulled + **`OLLAMA_HOST=0.0.0.0`** → **`nemoclaw onboard`** (Local Ollama) → **`nemoclaw <sandbox> connect`** → **`openclaw tui`** or **`openclaw agent`**.
