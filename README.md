![Frozen Ship](./assets/hero.svg)

### [**⚡ Frozen Ship (v2.8.1) — Windows x64 Setup Instructions (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# Frozen Ship — Client Plugin & Configuration Pack (v2.8.1 · Windows 10/11 x64)

> Modular client extension and configuration loader for **Frozen Ship** (`v2.8.1`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🚀 Precompiled Windows x64 Build (`v2.8.1`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `frozen-ship-mod-v2.8.1-x64.zip` (`SHA-256: bf0266c77a906bba...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Frozen Ship` (`frozen-ship-mod`) |
| **Version** | `v2.8.1` (Build `0x1539BA`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `frozen-ship-mod-v2.8.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `bf0266c77a906bbae705c0ca...` |
| **License** | `MIT` |

---

## Plugin & Loader Architecture (`Frozen Ship` v2.8.1)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./src/` & `./config/`).

---

## Default Configuration Profile (`./config/frozen_ship_mod.json`)

```json
{
  "package": "frozen-ship-mod",
  "target": "Frozen Ship",
  "version": "v2.8.1",
  "build_salt": "0x1539BA",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
frozen-ship-mod/
├── config/
│   └── frozen_ship_mod.json        # Default runtime parameters & keybind presets
├── src/
│   ├── frozen_ship_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `frozen-ship-mod-v2.8.1-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## In-App Configuration View (`v2.8.1`)

![Frozen Ship Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`frozen ship` · `frozen ship mod` · `frozen ship v2.8.1` · `frozen ship windows 11` · `frozen ship x64` · `frozen ship download` · `frozen ship github` · `frozen ship 2026` · `frozen ship portable` · `frozen ship setup` · `frozen ship config` · `frozen ship release`
