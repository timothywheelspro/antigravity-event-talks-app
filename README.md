# Antigravity Resource Hub & Sovereign Infrastructure Codelab

> Everything you need to compress the software development life cycle, build in the agent-first era, and architect your attention. Curated for the **Control Your World** community.
> 
> 🌐 **Live Global Portal:** [https://antigravity.controlyourworld.ltd/](https://antigravity.controlyourworld.ltd/)
>
> The hub's source is [`hub/index.html`](./hub/index.html). The old GitHub Pages address (`timothywheelspro.github.io/antigravity-event-talks-app/`) now redirects to the live hub. The redirect page is this repo's root `index.html`; `styles.css` and `script.js` belong to the retired page and are no longer loaded.

---

## Overview

This repository houses two integrated projects:

1. **Antigravity & Vibe Coding Resource Hub**: A standalone, cyberpunk-themed static portal (`index.html`, `styles.css`, `script.js`) showcasing core tooling across the agentic engineering landscape—including Google Antigravity, Model Context Protocol (MCP), Agent Development Kit (ADK), Google AI Studio, and Sovereign Infrastructure.
2. **Sovereign Infrastructure Codelab**: A structured, 3-part educational curriculum located in [`docs/`](./docs) powered by **VitePress**, teaching engineers how to treat cognitive attention with the exact same architectural rigor as network infrastructure.

---

## Course Curriculum: Sovereign Infrastructure & Attention Routing

The codelab lessons and hands-on exercises are located in the [`docs/`](./docs) directory:

### [Module 1: The Physics of the Stack (Awareness)](./docs/module-1-awareness.md)
* **Concepts:** Bandwidth as finite cognitive network capacity, Sources vs. Loads, and identifying **Dead Ports** (endpoints drawing current with zero compounding return).
* **Hands-on Lab:** Declarative Topology Audit using Mermaid.js flowcharts (`topology-audit.md`) mapping where your bandwidth flows between your Internal Circuit and external networks.

### [Module 2: Sovereign Infrastructure (Action)](./docs/module-2-action.md)
* **Concepts:** Moving operations off rent-seeking platforms onto hardware you physically control (the **Sentinel** node).
* **Hands-on Lab 2.1 (Origin Core):** Initialize `~/sentinel-core` and boot a lightweight, sovereign background origin service.
* **Hands-on Lab 2.2 (Canary Protocol):** Write and execute `canary-deploy.sh` enforcing *Verify-Before-Logging* with deterministic HTTP checks and strict exit codes (`exit 1`).

### [Module 3: Collapsing the Stack (Integration)](./docs/module-3-integration.md)
* **Concepts:** The Isomorphism (port 22 firewalling mapped to psychological boundaries) and Agentic Delegation via local Model-Routers (e.g. Ollama for workhorse tasks).
* **Hands-on Lab (Edge Drop Webhook):** Build and deploy `edge-drop.py`—a local Python webhook that inspects incoming requests, evaluates payload value, and returns `403 Forbidden` to actively drop low-value demands at the edge.
* **Hands-on Lab (Real Inputs — Git Push Gate):** Every `git push` on this repo is sent to the Edge Drop as a `git-push` event via `sentinel/hooks/pre-push`. WIP/fixup commits or pushes touching `.env`/cache paths get `403` and the push is refused. `sentinel/publish.sh` runs the full loop: gate → push → wait for Pages build → Canary against the live URL. Arm with `git config core.hooksPath sentinel/hooks`.

---

## Repository Structure

```text
├── hub/
│   └── index.html             # Antigravity Resource Hub (live at antigravity.controlyourworld.ltd)
├── index.html                 # GitHub Pages redirect to the live hub
├── styles.css                 # Retired page styling (no longer loaded)
├── script.js                  # Retired page script (no longer loaded)
├── _config.yml                # Keeps hub/ out of the GitHub Pages build
├── package.json               # Node dependencies & scripts for VitePress
├── docs/                      # Sovereign Infrastructure Codelab
│   ├── index.md               # Codelab introduction & feature cards
│   ├── module-1-awareness.md   # Module 1: Topology mapping & bandwidth
│   ├── module-2-action.md      # Module 2: Sentinel node & Canary protocol
│   ├── module-3-integration.md # Module 3: Edge Drop webhook & Model router
│   └── .vitepress/
│       └── config.mjs         # VitePress navigation, sidebar & theme config
└── .gitignore                 # Clean ignore rules for build cache & envs
```

---

## Getting Started Locally

### 1. View and deploy the Resource Hub
The hub is one self-contained file, `hub/index.html`, with its CSS inline. Preview it with a local web server:

```bash
python3 -m http.server 8000 --directory hub
```
Then visit `http://localhost:8000`.

It's served by the `antigravity-resource-hub` Cloudflare Worker (static assets only) at `antigravity.controlyourworld.ltd`. To publish a change:

1. Edit and commit `hub/index.html` here. Each commit is a version; `git log -- hub/index.html` is the history.
2. In the Cloudflare dashboard, open **Workers & Pages → antigravity-resource-hub → New deployment**, upload `hub/index.html`, and click **Deploy**.
3. To roll back, use **Deployments** in the dashboard, or redeploy an earlier commit's file.

GitHub Pages does not publish `hub/` (see `_config.yml`), so the Worker stays the only public copy.

### 2. Run the Sovereign Infrastructure Codelab (VitePress)
To launch the interactive documentation site:

```bash
# Install dependencies (requires Node.js)
npm install

# Start local dev server
npm run docs:dev

# Build static documentation
npm run docs:build
```
The documentation will be available at `http://localhost:5173`.

---

## License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for details.
