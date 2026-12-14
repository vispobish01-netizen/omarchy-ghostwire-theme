<div align="center">

# ◆ Ghostwire

**A crisp, standard-native obsidian cyan & deep violet instrument-panel theme for [Omarchy](https://omarchy.org).**

![Omarchy Theme](https://img.shields.io/badge/Omarchy-Official%20Registry-50dcc8?style=flat-square&labelColor=08090d)
![Resolution](https://img.shields.io/badge/Wallpapers-4K%20Cinema%20Trilogy%20%2B%20VFX-9e72e2?style=flat-square&labelColor=08090d)
![Contrast](https://img.shields.io/badge/Contrast-22%2F22%20WCAG%20AA%2FAAA-4eb8e0?style=flat-square&labelColor=08090d)
![License](https://img.shields.io/badge/License-MIT-50c882?style=flat-square&labelColor=08090d)

<br />

[![Ghostwire Showcase Banner](screenshots/04-showcase-banner.png)](screenshots/04-showcase-banner.png)

</div>

---

## Philosophy & Architecture

**Ghostwire** is crafted strictly around **standard native Omarchy conventions** — zero legacy CSS/conf bloat, zero custom window-manager hacks, and razor-sharp architectural precision. Every terminal, editor, browser, and Hyprland border derives cleanly from a single **22/22 WCAG AA/AAA** `colors.toml` built around an obsidian `#08090d` panel, signature Ghostwire cyan (`#50dcc8`), and deep telemetry violet (`#9e72e2`).

---

## Live Desktop Showcase

### Hero Workspace — Standard Omarchy Neovim + Instrument-Panel `btop`
[![Ghostwire Hero Preview](screenshots/01-hero-fracture-core.png)](screenshots/01-hero-fracture-core.png)

### Developer Terminal & Palette Showcase — Prism Core
[![Ghostwire Prism Terminal](screenshots/02-prism-core-terminal.png)](screenshots/02-prism-core-terminal.png)

### Native Omarchy Shell & Menu — Network Ghost
[![Ghostwire Network Ghost Shell](screenshots/03-network-ghost-shell.png)](screenshots/03-network-ghost-shell.png)

---

## 4K Cinema Wallpaper Trilogy & Physics VFX Intros

Pruned from 14 cluttered legacy files down to **3 museum-grade `3840x2160` (`4K` WebP)** artworks — AI-reconstructed via `Real-ESRGAN 5K → 4K` with 16-bit debanding and `AMD FidelityFX CAS` — paired with **3 custom `2560x1440` (`30fps`, `CRF 15`) Zero-Halo VFX intro animations** in `backgrounds/intros/` (volcanic shard gravitational assembly with plasma arcs & anamorphic lens flare, rotating machined titanium prism with hexagonal guides, and holographic laser rain-hood materialization).

| `1-fracture-core` | `2-prism-core` | `3-network-ghost` |
| :---: | :---: | :---: |
| [![Fracture Core](backgrounds/1-fracture-core.webp)](backgrounds/1-fracture-core.webp) | [![Prism Core](backgrounds/2-prism-core.webp)](backgrounds/2-prism-core.webp) | [![Network Ghost](backgrounds/3-network-ghost.webp)](backgrounds/3-network-ghost.webp) |

---

## Color Palette

### Core Surfaces & Typography

| Token | Hex | Swatch | Contrast on `#08090d` | Role |
| :--- | :---: | :---: | :---: | :--- |
| `darker_background` | `#040508` | ![](https://img.shields.io/badge/%20-%20-040508?style=flat-square) | — | Scrims & deep backdrop overlays |
| `dark_background` | `#06070b` | ![](https://img.shields.io/badge/%20-%20-06070b?style=flat-square) | — | Recessed containers & tooltips |
| `background` | `#08090d` | ![](https://img.shields.io/badge/%20-%20-08090d?style=flat-square) | — | Primary obsidian instrument canvas |
| `lighter_background` | `#141924` | ![](https://img.shields.io/badge/%20-%20-141924?style=flat-square) | — | Elevated cards & hover surfaces |
| `selection` | `#1b2840` | ![](https://img.shields.io/badge/%20-%20-1b2840?style=flat-square) | — | Deep cobalt selection highlight |
| `muted` | `#6e7c96` | ![](https://img.shields.io/badge/%20-%20-6e7c96?style=flat-square) | **4.73:1** `AA` | Comments, dim guides & inactive labels |
| `dark_foreground` | `#7d8ba6` | ![](https://img.shields.io/badge/%20-%20-7d8ba6?style=flat-square) | **5.80:1** `AA` | Secondary metadata & placeholders |
| `light_foreground` | `#a8b6d0` | ![](https://img.shields.io/badge/%20-%20-a8b6d0?style=flat-square) | **9.73:1** `AAA` | Subtle headers & active metadata |
| `foreground` | `#c8d2e6` | ![](https://img.shields.io/badge/%20-%20-c8d2e6?style=flat-square) | **13.09:1** `AAA` | Primary ghost-slate body text |
| `accent` | `#50dcc8` | ![](https://img.shields.io/badge/%20-%20-50dcc8?style=flat-square) | **11.76:1** `AAA` | Signature Ghostwire cyan accent |
| `bright_foreground` | `#e8f7f4` | ![](https://img.shields.io/badge/%20-%20-e8f7f4?style=flat-square) | **18.05:1** `AAA` | Pale ghost-cyan cursor & titles |

### Syntax & Semantic ANSI Palette

| Color | Normal | Bright | Normal Hex | Bright Hex |
| :--- | :---: | :---: | :---: | :---: |
| **Red** | ![](https://img.shields.io/badge/%20-%20-e05a68?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-f27e8c?style=flat-square) | `#e05a68` | `#f27e8c` |
| **Orange** | ![](https://img.shields.io/badge/%20-%20-dc8446?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-f0a068?style=flat-square) | `#dc8446` | `#f0a068` |
| **Yellow** | ![](https://img.shields.io/badge/%20-%20-dcb84c?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-f2d272?style=flat-square) | `#dcb84c` | `#f2d272` |
| **Green** | ![](https://img.shields.io/badge/%20-%20-50c882?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-7ae6a6?style=flat-square) | `#50c882` | `#7ae6a6` |
| **Cyan** | ![](https://img.shields.io/badge/%20-%20-50dcc8?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-78f0e0?style=flat-square) | `#50dcc8` | `#78f0e0` |
| **Blue** | ![](https://img.shields.io/badge/%20-%20-4eb8e0?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-7ad0f2?style=flat-square) | `#4eb8e0` | `#7ad0f2` |
| **Magenta** | ![](https://img.shields.io/badge/%20-%20-9e72e2?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-bc96f5?style=flat-square) | `#9e72e2` | `#bc96f5` |
| **Brown** | ![](https://img.shields.io/badge/%20-%20-9c8248?style=flat-square) | ![](https://img.shields.io/badge/%20-%20-bda368?style=flat-square) | `#9c8248` | `#bda368` |

---

## What's Included (100% Standard Omarchy)

- **`colors.toml`** — Modern Omarchy 22/22 WCAG AA/AAA palette driving all terminals, Neovim, Helix, VS Code, Obsidian, Chromium, Qt, keyboard RGB, and native `45deg` cyan → violet Hyprland borders.
- **`shell.toml`** — Clean, high-legibility native Omarchy shell styling across bar, launcher, menus, notifications, popups, polkit, and lock screen.
- **`btop.theme`** — Custom instrument-panel system monitor theme (cyan → blue → violet → crimson).
- **`icons.theme`** — Pairs natively with `Yaru-purple-dark`.
- **`backgrounds/` & `backgrounds/intros/`** — 3 `Real-ESRGAN` `4K` WebP cinema wallpapers + 3 custom `2560x1440` `30fps` physics VFX intro animations.

---

## Installation

### Official Registry

Listed on [omarchy.org/themes](https://omarchy.org/themes/):

```bash
omarchy theme install ghostwire
```

### Direct from GitHub

```bash
omarchy theme install https://github.com/vispobish01-netizen/omarchy-ghostwire-theme
omarchy theme set ghostwire
omarchy theme bg intro enable
```

---

## Credits & License

- **Theme Design:** [vispobish](https://github.com/vispobish01-netizen)
- **Icon Suite:** `Yaru-purple-dark`
- **License:** [MIT License](LICENSE)
