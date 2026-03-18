<p align="center">
  <h1 align="center">websnap</h1>
  <p align="center">
    Modern HTTrack alternative — download entire websites, including JavaScript-rendered SPAs, for offline use.
    <br />
    <br />
    <a href="https://www.npmjs.com/package/websnap"><img src="https://img.shields.io/npm/v/websnap.svg?style=flat-square&color=blue" alt="npm version" /></a>
    <a href="https://www.npmjs.com/package/websnap"><img src="https://img.shields.io/npm/dm/websnap.svg?style=flat-square&color=green" alt="npm downloads" /></a>
    <a href="https://github.com/uirip/websnap/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="MIT License" /></a>
    <a href="https://github.com/uirip/websnap/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/uirip/websnap/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" /></a>
    <a href="https://nodejs.org"><img src="https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg?style=flat-square" alt="Node.js >= 20" /></a>
    <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-5.6+-blue.svg?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /></a>
  </p>
  <p align="center">
    <a href="#quick-start">Quick Start</a> &middot;
    <a href="#features">Features</a> &middot;
    <a href="#httrack-alternative">HTTrack Alternative</a> &middot;
    <a href="#cli-reference">CLI Reference</a> &middot;
    <a href="https://ui.rip">ui.rip</a> &middot;
    <a href="https://websitedownloader.org">Website Downloader</a>
  </p>
</p>

---

> **websnap** is the capture engine behind [ui.rip](https://ui.rip) and the free [Website Downloader](https://websitedownloader.org). It powers thousands of website captures daily — from single-page marketing sites to complex authenticated SPAs.

## Why websnap?

Traditional website downloaders and web crawlers — wget, HTTrack, SingleFile, website copier tools — think in **URLs**. They follow links, download pages, move on. Modern SPAs don't work that way. SPAs have **states**, not pages. Clicking a nav link swaps the DOM without changing the URL. Opening a modal, switching a tab, toggling a billing period — all produce new visible states, all invisible to URL-based tools like HTTrack or wget.

websnap explores the **state tree**. It discovers interactive elements via the accessibility tree, clicks each one, detects DOM changes, snapshots new states, and recurses. The result is a complete offline archive of every reachable SPA state — HTML files with all CSS, images, fonts mirrored locally.

## Quick Start

### Install

```bash
npm install -g websnap
```

### Capture a website

```bash
websnap open https://example.com --output ./output
websnap auto --depth 3
websnap tree
websnap done
```

Output lands in `./output/` — open any `.html` file in a browser, fully offline.

### Use as a library

```typescript
import { Session, Rewriter, Differ } from 'websnap';

const session = new Session();
const differ = new Differ();

const hash = await differ.hash(htmlContent);
const rewritten = Rewriter.rewriteHtml(html, assetMap);
```

## Features

- **Auto-exploration** — BFS traversal of the state tree with configurable depth and state limits
- **ARIA-based element discovery** — finds interactive elements through the accessibility tree, stable across DOM mutations
- **Network-level asset capture** — intercepts every browser response (CSS, images, fonts) as it loads, no re-downloading
- **Offline HTML output** — all URLs rewritten to local paths, each snapshot works in a browser with no network
- **Template deduplication** — detects structurally identical pages (e.g. 1000 product pages) and limits crawl per template
- **State tree visualization** — ASCII tree and JSON export of all discovered states and the interactions that reached them
- **Daemon + CLI architecture** — persistent browser session, send commands from any terminal
- **CSS deep rewriting** — rewrites `url()`, `@import`, and `@font-face src` to point to local copies
- **Cycle detection** — hash-based state identity prevents infinite loops
- **Cross-platform paths** — domain normalization, safe filenames across OS

## How It Works

1. **Daemon/client architecture** — `websnap open` spawns a background daemon that launches a Playwright browser and listens on a TCP port. Subsequent commands connect as clients over line-delimited JSON.

2. **Live asset capture** — the daemon intercepts all network responses via Playwright's `page.route()`. Every response body is saved as the browser loads it. No separate download phase, no cookie issues.

3. **State-tree exploration** — `websnap auto` reads the accessibility tree, identifies interactive elements, clicks each one, checks if the DOM changed, and recurses. Backtracking restores parent states by replaying interaction sequences.

4. **State deduplication** — SHA-256 hashing of accessibility tree content. Two interactions that produce the same state are snapped once.

5. **HTML/CSS rewriting** — regex-based rewriting of every URL-bearing attribute (`src`, `href`, `srcset`, CSS `url()`, `@import`, `@font-face`). No external parser — works in both Node.js and service workers.

## Output Structure

```
output/
├── homepage.html                  # Each state as self-contained offline HTML
├── pricing.html
├── pricing--annual-toggle.html
├── about.html
├── bundle.json                    # Machine-readable state tree
└── _assets/                       # All captured resources, organized by domain
    ├── example_com/
    │   ├── assets/css/main.abc.css
    │   ├── assets/js/app.def.js
    │   └── images/hero.webp
    ├── cdn_example_com/
    │   └── libs/react.production.min.js
    ├── fonts_googleapis_com/
    │   └── css2
    └── fonts_gstatic_com/
        └── s/inter/v13/abc.woff2
```

Assets are organized under `_assets/<domain>/<path>`. Domains are normalized (`www.example.com` → `example_com`). All URLs in HTML and CSS are rewritten to relative paths. Resources are shared across snapshots — each file is captured once.

## Workflow Examples

### Full auto (simplest)

```bash
websnap open https://myapp.com
websnap auto --depth 3
websnap tree
websnap done
```

### Auto with filters

```bash
websnap open https://myapp.com
websnap auto --include "nav a, .sidebar a" --exclude ".footer *, .cookie-banner *" --depth 2
websnap done
```

### Mixed: auto + manual for authenticated sections

```bash
# Explore public pages
websnap open https://myapp.com
websnap auto --depth 2

# Manually log in
websnap goto https://myapp.com/login
websnap fill textbox "Email" "demo@test.com"
websnap fill textbox "Password" "pass123"
websnap click button "Sign in"

# Explore authenticated section
websnap auto --depth 2
websnap done
```

## CLI Reference

### Session

| Command | Description |
|---------|-------------|
| `websnap open <url>` | Start a daemon, launch browser, open URL |
| `websnap done` | Finish session, stop daemon |
| `websnap kill` | Force-stop the daemon |
| `websnap status` | Show session info (URL, state count, asset count, domains) |

<details>
<summary><code>open</code> options</summary>

| Flag | Default | Description |
|------|---------|-------------|
| `--output <dir>` | `./output` | Output directory |
| `--port <port>` | auto | Daemon TCP port |
| `--wait <ms>` | `1000` | Settle time after actions |
| `--viewport <WxH>` | `1280x800` | Browser viewport size |
| `--headless` / `--no-headless` | headless | Show or hide browser window |
| `--session <name>` | `default` | Named session (run multiple in parallel) |

</details>

### Exploration

| Command | Description |
|---------|-------------|
| `websnap auto` | Auto-explore the state tree |
| `websnap tree` | Print the state tree |

<details>
<summary><code>auto</code> options</summary>

| Flag | Default | Description |
|------|---------|-------------|
| `--depth <n>` | `3` | Max tree depth |
| `--max-states <n>` | `100` | Stop after N snapshots |
| `--include <selector>` | — | Only follow elements matching selector |
| `--exclude <selector>` | — | Skip elements matching selector |
| `--max-per-template <n>` | `1` | Max pages per structural template |

</details>

### Manual Commands

| Command | Description |
|---------|-------------|
| `websnap snap --label <name>` | Snapshot current state to offline HTML |
| `websnap click <role> <name>` | Click an element by ARIA role and name |
| `websnap fill <role> <name> <value>` | Fill an input by ARIA role and name |
| `websnap goto <url>` | Navigate to a URL |
| `websnap snapshot` | Print the accessibility tree |
| `websnap screenshot [path]` | Take a screenshot |

All commands accept `--session <name>` and `--port <port>` for targeting a specific daemon.

## Comparison

<details>
<summary><strong>vs Traditional Crawlers</strong> (wget, HTTrack, SingleFile)</summary>

| Feature | wget | HTTrack | SingleFile | **websnap** |
|---------|:----:|:-------:|:----------:|:-----------:|
| URL-based crawling | Yes | Yes | N/A | Yes |
| SPA state discovery | No | No | No | **Yes** |
| JavaScript execution | No | No | Via browser | **Yes** |
| Accessibility tree traversal | No | No | No | **Yes** |
| Live asset interception | No | No | No | **Yes** |
| Offline HTML output | Yes | Yes | Yes | **Yes** |
| Template deduplication | No | No | No | **Yes** |

</details>

<details>
<summary><strong>vs Browser Automation Libraries</strong> (Puppeteer, Playwright)</summary>

| Feature | Puppeteer | Playwright | **websnap** |
|---------|:---------:|:----------:|:-----------:|
| Browser control | Manual scripting | Manual scripting | **Automatic exploration** |
| State discovery | Write your own | Write your own | **Built-in BFS traversal** |
| Asset capture | DIY | DIY | **Live network interception** |
| Offline HTML output | DIY | DIY | **Built-in** |
| Cycle detection | DIY | DIY | **SHA-256 state hashing** |
| Template dedup | DIY | DIY | **Built-in** |
| Daemon architecture | No | No | **Persistent session over TCP** |

Puppeteer and Playwright are excellent browser automation libraries. websnap builds on top of Playwright to provide a complete capture solution — you describe *what* to capture, not *how* to automate a browser.

</details>

## HTTrack Alternative

Looking for a modern HTTrack alternative? HTTrack was the gold standard for mirroring websites in the early 2000s, but the web has changed. Most sites today are JavaScript-heavy SPAs — React, Next.js, Vue, Angular — where content is rendered client-side. HTTrack can't execute JavaScript, so it downloads empty shells instead of actual pages.

**websnap** is built for the modern web:

| | HTTrack | **websnap** |
|---|:---:|:---:|
| Static HTML sites | Yes | **Yes** |
| JavaScript-rendered pages | No | **Yes** |
| Single Page Applications (SPAs) | No | **Yes** |
| React / Next.js / Vue / Angular | No | **Yes** |
| Interactive state capture (modals, tabs, dropdowns) | No | **Yes** |
| CSS/font/image capture | Yes | **Yes** |
| Offline browsing | Yes | **Yes** |
| Template deduplication | No | **Yes** |
| Active development | No (last release 2017) | **Yes** |

### Migrating from HTTrack

If you've been using HTTrack (or `httrack` on the command line), switching is straightforward:

```bash
# HTTrack
httrack "https://example.com" -O "./output" "+*.example.com/*"

# websnap equivalent — also captures JS-rendered content and SPA states
websnap open https://example.com --output ./output
websnap auto --depth 3
websnap done
```

websnap also works where HTTrack can't — sites behind login walls, cookie consent banners, and SPAs that load content dynamically. See [Workflow Examples](#workflow-examples) for authenticated capture and advanced filtering.

## Used In Production

websnap is the capture engine powering:

| Product | Description |
|---------|-------------|
| [**ui.rip**](https://ui.rip) | Full capture-to-code pipeline — turns any website into a working Next.js project |
| [**Website Downloader**](https://websitedownloader.org) | Free website downloader — save any website for offline use |

## Pipeline Position

websnap is Stage 1 (Capture) of the [ui.rip](https://ui.rip) pipeline:

```
websnap (capture) → webprobe (inspect) → webast (analyze) → web2next (generate) → webdiff (verify)
```

The capture output is consumed downstream by [webast](https://github.com/uirip/uirip) for structural analysis and [web2next](https://github.com/uirip/uirip) for Next.js project generation.

## Architecture

```
websnap/
├── core/           # Shared platform-agnostic library (Node.js + service workers)
├── driver/         # Playwright browser driver (BrowserDriver interface)
├── cli/            # Node.js CLI (daemon/client TCP architecture)
├── probe/          # Standalone probe pipeline (browser → webprobe → bundle)
└── test/           # Unit, E2E, and SPA integration tests
```

<details>
<summary><strong>Module details</strong></summary>

### `core/` — Shared Library

Platform-agnostic code. No Node.js or browser-specific dependencies.

| File | Purpose |
|------|---------|
| `types.ts` | Shared type definitions (StateNode, Interaction, CapturedAsset, etc.) |
| `rewriter.ts` | Regex-based HTML/CSS URL rewriting |
| `differ.ts` | State detection via SHA-256 hashing |
| `session.ts` | State tree management |
| `assets.ts` | Asset tracking |
| `navigator.ts` | Cross-page navigation injection |
| `utils/sanitize.ts` | URL/domain normalization |
| `utils/label.ts` | Filesystem-safe label generation |
| `utils/template-tracker.ts` | Structural template deduplication |

### `cli/` — Node.js CLI

| File | Purpose |
|------|---------|
| `cli.ts` | CLI entry point (Commander.js) |
| `daemon.ts` | TCP server, session lifecycle, write-to-disk |
| `daemon-manager.ts` | Daemon spawning and discovery |
| `client.ts` | TCP client for sending commands |
| `explorer.ts` | Auto-explore engine (BFS, backtracking, cycle detection) |
| `snapshotter.ts` | HTML capture and rewriting |
| `snap-queue.ts` | Snapshot queueing with dedup |
| `prober.ts` | Webprobe integration |

### `probe/` — Probe Pipeline

| File | Purpose |
|------|---------|
| `config.ts` | `ProbeConfig` type and defaults |
| `index.ts` | Orchestrator |
| `page-probe.ts` | Per-page probe: HTML, webprobe injection, screenshot, network log |
| `crawler.ts` | Route discovery via Next.js manifests, sitemap.xml, or link crawl |
| `manifest-capture.ts` | Next.js build manifest extraction |
| `rsc-capture.ts` | React Server Component payload fetch and parse |
| `asset-capture.ts` | Asset URL collection and batch download |
| `stylesheet-capture.ts` | Browser-injectable CSS rule capture |
| `bundle-writer.ts` | Bundle directory writer |

</details>

## Requirements

- **Node.js** >= 20
- **pnpm** >= 10
- **Playwright** (Chromium is auto-installed via `npx playwright install chromium`)

## Development

```bash
git clone https://github.com/uirip/websnap.git
cd websnap
pnpm install
pnpm run build              # Compile core/ + driver/ + cli/ → dist/
pnpm run dev                # Run CLI from source (tsx)

pnpm test                   # Unit tests (Vitest)
pnpm run test:e2e           # E2E tests
pnpm run test:spa           # SPA integration tests
```

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

**What we accept:** Bug fixes, new crawl strategies, performance improvements, documentation, examples.

```bash
git clone https://github.com/<your-username>/websnap.git
cd websnap && pnpm install && pnpm test
```

## Star History

<a href="https://star-history.com/#uirip/websnap&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=uirip/websnap&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=uirip/websnap&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=uirip/websnap&type=Date" />
 </picture>
</a>

## License

MIT — see [LICENSE](./LICENSE) for details.

---

<p align="center">
  <sub>Built by the <a href="https://ui.rip">ui.rip</a> team. The capture engine behind <a href="https://websitedownloader.org">Website Downloader</a>.</sub>
</p>
