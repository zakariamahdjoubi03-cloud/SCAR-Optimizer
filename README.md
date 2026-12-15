<!--
  Copyright (c) 2026 scar. All rights reserved.
  Discord (Primary): https://discord.com/users/989509070908174406
  Discord (Backup):  https://discord.com/users/771828783874572338
-->

# SCAR Optimizer

**SCAR Optimizer** is a lightweight Windows desktop application built with **Tauri v2**, **Rust**, **React 19**, **TypeScript**, and **Tailwind CSS v4**. It analyzes your PC hardware, scans your installed games across major launchers, monitors active gameplay with near-zero overhead, tunes Windows/CPU/RAM/GPU/Storage/Network settings safely, and optimizes game graphics across all genres to get the best possible visual quality and smooth frame rates for your exact machine.

> **Download Latest Release (`v1.6.1`):** [GitHub Releases — SCAR-Optimizer](https://github.com/zakariamahdjoubi03-cloud/SCAR-Optimizer/releases/latest)

---

## Key Features

### 1. PC Hardware & Resource Analyzer
- **Deep System Inspection:** Detects GPU model, 64-bit VRAM capacity, real driver version (NVIDIA / AMD / Intel), AI upscaling capabilities (**NVIDIA DLSS**, **DLSS Frame Generation**, **NVIDIA Reflex**, **AMD FSR 2/3**, **Intel XeSS**), CPU cores/threads and active power plan, RAM & Pagefile usage, storage drive types (**NVMe / SSD / HDD**), display resolution and refresh rate, and Windows **Game Mode** & **HAGS** status.
- **PC Readiness Score (`S`–`D`):** Computes a 0–100 hardware readiness score with actionable pre-game optimization recommendations.
- **Background Resource Manager:** Identifies heavy background applications consuming RAM/CPU and lets you safely close individual apps or close all at once directly from the UI (automatically protecting essential Windows processes and WebView2).

### 1.5. One-Click Full Tweak (`Full Tweak`)
- **Unified 6-Pillar Optimizer:** Applies **Windows + CPU + RAM + GPU Driver + Storage + Network** optimizations in one safe, sequential, hardware-guarded pass with live 6-stage progress (`full-tweak-progress`) and an **Overall PC Optimization Progress %** bar.
- **3 Unified Plans with Combined Estimated Gains:** **Full Safe Boost (100% Safe)**, **Full Pro Gaming (Recommended)**, and **Full Extreme Max** — each displaying combined hardware-calibrated estimates (`Avg FPS`, `1% Low`, `Latency`, `Free RAM`).
- **Full Control & Safety:** Toggle any of the 6 pillars on/off before applying, one-click **Run as Admin (Single UAC)** relaunch to avoid repeated prompts, optional **Windows System Restore Point**, one-click **Restore All Defaults** across all 6 pillars, and confirmed **Restart PC Now** when reboot-required tweaks are applied.

### 2. Multi-Launcher Game Library & SteamDB Integration
- **Universal Launcher Discovery:** Automatically scans installed games from **Steam**, **Epic Games**, **Ubisoft Connect**, **EA App**, **Rockstar Games Launcher**, **GOG Galaxy**, **Xbox / PC Game Pass**, **Battle.net**, **Riot Games**, plus custom manual folders.
- **SteamDB Primary Reference:** Enriches games with real SteamDB / Steam Store categories and genres (cached locally), filters out non-game utilities (e.g., Wallpaper Engine, Lossless Scaling, Xbox GameSave folders), and classifies titles into **Story Mode**, **Online / Multiplayer**, **Simulation**, and **Single-Player**.
- **Smart Status Indicators:** Clearly distinguishes optimizable story-mode titles, warns when a game is installed on a slow HDD, provides one-click SteamDB lookup and direct links, and displays an **Optimized** badge once a game's settings match the target profile.

### 3. Universal Graphics Tuning Engine (All Game Genres — 3 Modes)
Works universally across all GPUs (dedicated & integrated) and **all PC game genres** (Story Mode, Online / Multiplayer, Competitive FPS, Simulation, Co-op, and Single-Player):
- **Max Quality (`max_quality`):** Pushes visual fidelity to the maximum supported settings for cinematic storytelling.
- **Quality + FPS (`quality_60`):** Maximizes graphics quality while maintaining a smooth 60+ FPS baseline.
- **Performance (`max_fps`):** Prioritizes maximum frame rates (60+ FPS) above visual extras.
- **AI Upscaling & Frame Pacing:** Automatically enables GPU-supported AI upscalers (**DLSS**, **FSR 2/3**, **XeSS**), disables **V-Sync** on mid/high-tier GPUs, and keeps FPS caps **Unlimited** so high-refresh monitors are never restricted.
- **Dynamic Per-Game Scale Inference:** Reads each game's actual config format (`.xml`, `.ini`, `.json`, `.cfg`) to respect real engine limits and only shows pending changes that haven't been applied yet.
- **Smart Driver-First Tuning with Automatic iGPU Fallback:** When a dedicated GPU and vendor driver app are present (**NVIDIA Control Panel / NVIDIA App** via native `nvapi64.dll` DRS, **AMD Software: Adrenalin Edition**, or **Intel Arc**), clicking **Apply Settings** tunes the game's per-game 3D profile **exclusively inside the GPU driver app** (matching exact Control Panel settings 1:1 with zero game file edits). On systems with **integrated graphics (iGPU)** or without a dedicated GPU driver app, Graphics Tuning automatically switches to safe **in-game config file tuning** (`.xml` / `.ini` / `.json`) with backup & restore controls.
- **60+ FPS Hardware-Based Plan Recommendation:** Automatically recommends **Max Quality** (when your GPU can sustain 60+ FPS on Max Quality at your display resolution), **Quality + FPS**, or **Performance**, with a one-click **Use Recommended** shortcut.

### 4. Low-Overhead Live Monitor & Background Auto-Tuner
- **Real-Time Telemetry:** Tracks active game FPS / Frame Time, GPU load & temperature, VRAM usage, CPU load, and system/game RAM with <0.3% CPU overhead and live telemetry charts.
- **Bottleneck Classifier:** Diagnoses whether a session is `Stable 60 FPS`, `GPU-Bound`, `VRAM-Bound`, or `CPU-Bound`.
- **Closed-Loop Auto-Tuner:** Optionally monitors optimizable games silently in the background while you play and automatically applies targeted tweaks (with automatic backup) after you exit if performance bottlenecks were detected.

### 5. Windows Optimization & AI Debloat Tweaker (3 Safe Plans)
- **Plan 1 — Safe Performance:** Ultimate/High Performance power plan, CPU Power Throttling off, PCIe ASPM & USB Suspend off, Game Mode, HAGS, MMCSS gaming priority, and Network Throttling off — zero changes to Windows apps or UI.
- **Plan 2 — Tweaks + Stop AI & Bloat:** Includes Plan 1 plus disabling Windows Copilot, Windows Recall / AI Snapshots, Bing AI Start Search, Widgets, Telemetry/Consumer Ads, background UWP apps, Delivery Optimization P2P, and gaming auto-restarts — while strictly preserving **Microsoft Store**.
- **Plan 3 — Extreme + Services, Registry & Minimal UI:** Includes Plan 1 & 2 plus safe non-essential Services tuning, deep Registry tweaks (`Win32PrioritySeparation`, `SystemResponsiveness=0`, `DisablePagingExecutive`, NTFS LastAccess), lightweight Windows UI/Personalization (disabling transparency & animations while keeping smooth fonts), and raw Mouse/Sticky Keys ergonomics — with **Microsoft Store** always protected.
- **Built-in Safety & Extras:** Automatic pre-apply JSON backup snapshots, optional Windows System Restore Point creation, one-click **Restore Windows Defaults**, live Before/After Process & RAM counters, **Hardware-Calibrated Estimated Improvement Percentages** per plan (Avg FPS, 1% Low, RAM freed, CPU load & Latency), DirectX/NVIDIA/AMD Shader & Temp cache cleaner, **Official Intel, AMD & NVIDIA CPU + GPU Specifications Safety Catalogs** (auto-tailors power/thermal/HAGS/PCIe ASPM/scheduling limits per exact CPU & GPU family — including AMD Dual-CCD X3D CCD parking protection, Intel Core Ultra 200V/U thermal guards, AMD RDNA2/Polaris & Intel Arc HAGS/ASPM guards, and low-thread audio protection), **Auto Pre-Game Boost**, Smart Restart-Required summary, and `.json` Profile Export/Import.

### 6. Architecture-Aware CPU Tweaker (`CPU Tweaks`)
- **Live `powercfg` & HPET Diagnostics:** Reads active processor power scheme values (`PERFBOOSTMODE`, `PROCTHROTTLEMIN`, `CPMINCORES`, `HETERO_POLICY`, `PERFAUTONOMOUS`), detects forced HPET (`useplatformclock=yes`) with 1-click fix, and adapts to Intel Hybrid P+E, AMD Dual-CCD 3D V-Cache, and Mobile TDP envelopes.
- **3 Safe Reversible Plans with Estimated % Gains:** **Safe Responsiveness** (Boost Mode, Min State, Power Throttling Off, Auto High Game Priority, optional Laptop Cool Boost 99%), **Pro Gaming Scheduler** (Core Unparking with automatic AMD Dual-CCD X3D protection, Intel Hybrid P-Core policy, `Win32PrioritySeparation=0x26`, Autonomous Boost), and **Extreme Latency** (`SystemResponsiveness=0` with low-thread audio guard, `DisablePagingExecutive=1`, `CPMAXCORES=100%`, optional Desktop-only Idle Disable).
- **Zero Overvolting & One-Click Restore:** Never touches BIOS voltages or security mitigations; saves automatic JSON snapshots with one-click **Restore CPU Defaults**.

### 7. Capacity-Aware RAM Tweaker & Memory Manager (`RAM Tweaks`)
- **Live DIMM, Visual Slot Map & XMP/EXPO Diagnostics:** Reads physical DIMMs (`Win32_PhysicalMemory`), displays a **Visual DIMM Slot Map** (warning if 2 sticks are seated in adjacent single-channel slots), detects **DDR4/DDR5**, **Dual-Channel vs Single-Channel**, **XMP / DOCP / EXPO** base-speed bottlenecks, **Pagefile health & NVMe/SSD location**, **VBS / Core Isolation (HVCI)** impact (read-only), and **AAA RAM Headroom**.
- **Instant Cleaner, Non-Destructive Process Trim & 2-Second Speed Test:** One-click **Clean RAM Now** with live `+X.XX GB Freed` feedback, **Trim RAM** for Top 3 background consumers (reclaims 1–3 GB without closing browsers/Discord), and a 2-second multi-threaded **RAM Bandwidth Benchmark (`GB/s`)**.
- **3 Capacity-Guarded Plans & ISLC-Style Auto-Cleaner:** **Safe Memory Relief** (Instant Trim, ISLC-style Auto-Clean + Auto-Trim on Game Launch + `>85%` Memory Leak Guard, `LargeSystemCache=0`, UWP background hoarding off), **Pro Gaming Memory Manager** (Memory Compression off locked on `≤12 GB`, Page Combining off, SysMain off on SSD, `ClearPageFileAtShutdown=0`), and **Extreme RAM & SvcHost** (`DisablePagingExecutive=1` locked on `<16 GB`, `SvcHostSplitThresholdInKB` scaling, App PreLaunch off, and mandatory **Pagefile Protection Policy** that never disables Pagefile) — all with automatic JSON backup snapshots and one-click **Restore RAM Defaults**.

### 8. Automatic GPU Driver Tweaker (`GPU Tweaks`)
- **Direct Driver Control Panel Tuning:** Automatically configures **NVIDIA Control Panel / NVIDIA App** (native `nvapi64.dll` DRS API — 10 GB Shader Cache, Low Latency Mode, Highest Refresh Rate, Threaded Optimization, Power Management, Texture Filtering, V-Sync App-Controlled, Unlimited FPS), **AMD Software: Adrenalin Edition** (UMD Registry — Anti-Lag, Shader Cache, Texture Filtering, Tessellation cap, Desktop ULPS Off), and **Intel Graphics / Arc** (Low Latency, Adaptive Tessellation & ReBAR diagnostics).
- **3 Hardware-Calibrated Plans with Estimated % Gains:** **Safe Driver**, **Pro Gaming Driver** (including optional MPO multi-monitor stutter fix), and **Enthusiast AIB Power** (strictly VBIOS-clamped Power Limit slider locked automatically on Laptops, OEM boards, or if live GPU temp ≥ 80°C — zero overvolting).
- **Live GPU Diagnostics & One-Click Restore:** Real-time Temp/TjMax, Power Draw/VBIOS limits, Throttle Reason, Resizable BAR status, AI driver readiness alert with official vendor download links, one-click Driver Control Panel launcher, and automatic pre-apply backup snapshots with one-click Restore.

### 9. Media-Aware Storage Drives Optimizer (`Storage Tweaks`)
- **Live SMART Health, Temperature & DirectStorage Diagnostics:** Inspects every fixed drive (`NVMe`, `SATA SSD`, `HDD`) for model, free space (`>85%` SLC-cache warning), SMART health, temperature (`≥70°C` NVMe thermal throttle alert), wear percentage, DirectStorage readiness, and per-drive AAA gaming badges.
- **2-Second Sequential + 4K Random Speed Benchmark & Quick Tools:** Measures real sequential read/write (`MB/s`) and 4K random read throughput on any drive, with dedicated one-click **Trim SSDs Now (`ReTrim`)** and **Clean Cache (`+GB Freed`)** actions.
- **3 SSD-Safe Reversible Plans:** **Safe SSD/NVMe Health** (TRIM enabled, native `ReTrim`, NTFS Last-Access & 8.3 filenames off), **Pro Gaming I/O** (Hard Disk Turn-Off Never, pause `WSearch` indexing, NVMe/AHCI Link Power Management Active, optional Desktop `hiberfil.sys` off to reclaim 6–16 GB), and **Extreme Asset Streaming** (`NtfsMemoryUsage=2` locked on `<16 GB` RAM, disable scheduled SSD defrag, clean Temp/Shader caches, and mandatory **Never Defrag SSDs** protection) — with automatic JSON backup snapshots and one-click **Restore Storage Defaults**.

### 10. Low-Latency Network Tweaker (`Network Tweaks`)
- **Active Adapter & Live Ping/DNS Benchmark:** Automatically detects Wired Ethernet vs Wi-Fi, link speed, and active DNS; runs concurrent live Ping, Jitter, Packet Loss, and Steam server latency tests across **Cloudflare (`1.1.1.1`)**, **Google (`8.8.8.8`)**, **Quad9 (`9.9.9.9`)**, and **OpenDNS (`208.67.222.222`)** to pick the fastest DNS.
- **3 Safe Reversible Plans with Estimated % Gains:** **Safe Low-Latency** (Network Throttling Off, P2P Uploads Off, Fastest DNS, TCP Auto-Tuning & DNS Flush), **Pro Gaming Stack** (Disable Nagle's Algorithm, QoS 0% cap, EEE & LSO Off on Wired, Wi-Fi Anti-Spike Guard on Wi-Fi), and **Extreme Competitive** (Multi-Core RSS, Interrupt Moderation Off & Flow Control Off on Wired Desktop Ethernet).
- **Safety & Recovery:** Automatic Wi-Fi & Laptop guards, pre-apply JSON snapshots with one-click **Restore Network Defaults** (DHCP/Registry/NIC), instant DNS flush, and one-click **Winsock Stack Reset**.

### 11. Official App Installer Hub (`App Installer`)
- **47 Curated Gaming, Developer & Windows Essentials (Powered by Microsoft `winget`):** One-click silent installation of **Gaming Runtimes** (VC++ 2015–2022 x64/x86, DirectX, .NET 8, PhysX), **Game Launchers & Tools** (Steam, Epic, Ubisoft, EA, GOG, Battle.net, Discord, MSI Afterburner, HWiNFO64, OBS, Playnite, NVIDIA App, FanControl), **Programming & Dev** (VS Code, Cursor, Git, Windows Terminal, Node.js LTS, Python 3.12, Rustup, PowerShell 7, GitHub Desktop, Docker, DBeaver, Postman, JetBrains Toolbox, Visual Studio 2022, Notepad++), and **Windows Essentials** (7-Zip, PowerToys, Everything, VLC, ShareX, CPU-Z, GPU-Z, CrystalDiskInfo, Brave, Chrome, Firefox, Spotify, Telegram, qBittorrent).
- **One-Click Starter Packs, Global `winget` Search & Post-Format Presets:** Includes **Gaming Essentials**, **Developer Starter**, and **Fresh Windows Setup** packs, live search across the entire official `winget` repository for any Windows app, live per-app install progress bar, **Update / Update All**, and `.json` Preset Export/Import for fast post-format restores.

### 12. Deep App Uninstaller & Leftover Cleaner (`App Uninstaller`)
- **Universal Win32 + Microsoft Store (UWP) Discovery:** Scans all Windows Uninstall Registry hives (`HKLM`, `WOW6432Node`, `HKCU`) plus non-framework Microsoft Store apps with size, publisher, version, install date, **Windows Bloatware** tagging, **Broken Entry** detection, and one-click **Open Folder**.
- **Root-Level 6-Category Deep Leftover Scanner:** Automatically stops running app services/processes before removal, executes Win32/MSI/Inno/NSIS/UWP uninstallers silently in the background without UAC spam, and scans leftovers across **Folders**, **Temp & Cache**, **Windows Services**, **Registry (`HKCU` / `HKLM` / `WOW6432Node` / `Run`)**, **Shortcuts**, and **Scheduled Tasks** — while strictly protecting **Microsoft Store**, **Windows Security**, **WebView2**, **GPU/Audio/LAN Drivers**, **VC++ / .NET Runtimes**, and **SCAR Optimizer**.
- **Persistent Background State & Sticky Action Bar:** Switching tabs mid-uninstall preserves live progress and all discovered leftovers, and a floating sticky bottom bar keeps **Uninstall Selected** accessible anywhere while scrolling long lists.

### 13. Startup Manager, Deep System Cleaner, Quick Profiles & Health Checks
- **Quick Profile Switcher (`Gaming` / `Streaming` / `Quiet-Work`):** Instant top-bar mode switcher that activates High/Ultimate Performance + Standby RAM trim (closing heavy browsers in Gaming Mode, protecting OBS & Discord in Streaming Mode, or restoring Balanced thermals in Quiet/Work Mode).
- **Startup & Boot Manager (`Startup Manager`):** Scans Windows `HKCU`/`HKLM`/`WOW6432Node` Run keys and Startup folders with **High/Medium/Low** boot impact tags, native reversible `StartupApproved` toggle, and hard OS/Driver/SCAR protection.
- **Deep Junk & Cache Cleaner (`System Cleaner`):** Previewable cleanup for Windows/User Temp, GPU/DirectX Shader Caches, Windows Update Download Cache, Crash Dumps, Recycle Bin (optional), and **Browser Caches Only** (strictly protecting passwords, cookies, and history).
- **Before & After Benchmark Report + Can My PC Run It? (`Est. FPS`):** Save a **Before** baseline snapshot inside **Full Tweak** to compare real RAM, process count, and optimization score gains after tweaking, plus live hardware-calibrated **1080p / 1440p FPS estimates** on every game card in **Games Library**.
- **Smart Health Alerts & Drivers/BIOS Health Check:** Automatic alerts inside **System Resources** for GPU temp `≥ 85°C`, `C:` drive `≥ 90%` full, or RAM `≥ 90%`, plus a **Drivers & BIOS Health Check** card with official vendor download links.

### 14. Input Lag, Display Toolkit, Privacy Shield, Power Studio & Repair Center
- **Peripherals & Input Lag + Display & Hz Toolkit (`Input & Display`):** Reversible 1:1 Raw Mouse curve, fast keyboard repeat, accessibility hotkey disable, safe HID queues, **Live Mouse Polling Rate Tester (`125Hz – 8000Hz`)**, **Live Monitor Hz Test**, `ms-settings:display` shortcut, and full-screen **Dead Pixel Checker**.
- **Privacy & Telemetry Shield + SCAR Ultimate Power Studio (`Privacy & Power`):** Individual reversible Windows telemetry/advertising/activity/location toggles with 1-click Max Privacy, plus 1-click installation & management of the custom **SCAR Gaming Ultimate** power plan.
- **Windows Repair Toolbox + Unified Backup Center (`Repair & Backups`):** 1-click `SFC /scannow`, `DISM /RestoreHealth`, Microsoft Store `wsreset`, Icon Cache reset, full Network Stack repair, manual Restore Point creation, and a unified view of all JSON snapshots & Windows Restore Points with **Prune Old Snapshots**.
- **Large Files Finder (`> 500 MB`) & Global Hotkey (`Ctrl+Shift+G`):** Built into **System Cleaner** to inspect the top 20 largest user files safely, plus `Ctrl+Shift+G` for instant Gaming Mode + Standby RAM trim.

### 15. Desktop Polish, Languages & Windows Integration
- **6 Languages with Full RTL/LTR Support:** **Arabic (`ar`)**, **English (`en`)**, **French (`fr`)**, **German (`de`)**, **Turkish (`tr`)**, and **Spanish (`es`)** — including a pre-install language selector in the Windows NSIS installer that carries over automatically on first launch.
- **Dark, Light & System Default Themes:** Clean Graphite desktop interface supporting **Dark**, **Light**, and automatic **System Default** theme switching.
- **Windows Startup & Rich System Tray Quick Menu:** Supports **Start with Windows**, **Keep launcher running when closed**, native Windows global hotkey **`Ctrl+Shift+G`** (works even inside fullscreen games via Win32 `RegisterHotKey`), and instant Tray right-click actions (**Gaming Mode**, **SCAR Power Balanced**, **Clean RAM Now**, **Open**).
- **Verified SHA-256 Auto-Updater & Post-Format Profile Export/Import:** Automatically verifies downloaded updates against official GitHub `SHA256SUMS.txt` before replacing old versions, plus 1-click **Export / Import Full PC Profile (`.scar.json`)** in Settings for fast post-format restores.
- **Smart Game Auto-Booster & Disk Space Analyzer:** Automatically switches to **SCAR Gaming Ultimate** + Standby RAM trim when a game launches and restores **SCAR Power Balanced** when it exits, plus a visual **Disk Space Analyzer** (Top 10 folders on `C:`) inside **System Cleaner**.
- **Startup Welcome Modal (5s Auto-Close) & Post-Update "What's New" Modal:** Displays a 6-language welcome dialog confirming SCAR Optimizer is **100% Free** (with anti-scam notice and Discord links) for new users, and automatically displays a **"What's New"** release-highlights popup once on the very first launch after upgrading (with **Try It Now** quick-jump shortcuts, collapsible **Previous Versions** history, and a Settings shortcut).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Desktop Runtime** | Tauri v2 (`tray-icon`, `tauri-plugin-dialog`) |
| **Backend** | Rust (`sysinfo`, `winreg`, `reqwest`, `tokio`, `serde`, `thiserror`) |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons |
| **Typography** | IBM Plex Sans, IBM Plex Sans Arabic, IBM Plex Mono (`tabular-nums`) |

---

## Download & Installation

> **Note:** SCAR Optimizer is distributed as **proprietary, pre-built Windows installers** only. Source code is not publicly distributed.

### 1. Download Official Installer
Download the latest official release from **[GitHub Releases](https://github.com/zakariamahdjoubi03-cloud/SCAR-Optimizer/releases/latest)**:
- **EXE Installer (Official 6-language setup):** `SCAR.Optimizer_x.x.x_x64-setup.exe`
- **Checksums:** `SHA256SUMS.txt`

### 2. Install & Launch
1. Run the downloaded `.exe` installer and select your preferred language (`العربية`, `English`, `Français`, `Deutsch`, `Türkçe`, or `Español`).
2. Launch **SCAR Optimizer** from your Start Menu or Desktop shortcut (automatically elevates as Administrator).
3. Future updates are detected automatically on launch and installed cleanly in-app with SHA-256 verification.

### 3. Verify Download Integrity (Optional)
You can verify your installer against the official `SHA256SUMS.txt` file from the release page using PowerShell:
```powershell
Get-FileHash ".\SCAR.Optimizer_1.6.1_x64-setup.exe" -Algorithm SHA256
```

### System Requirements
- **OS:** Windows 10 (64-bit) or Windows 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 (pre-installed on Windows 10/11)
- **Updates:** Automatic built-in update check on startup with direct in-app installation from official GitHub Releases.

---

## Changelog & Future Additions

> **Maintainer Note:** Update this section and the relevant sections under **Key Features** whenever new features or improvements are added to SCAR Optimizer.

### v1.6.1 (Maintenance & Polish Update)
- **Update — Full 6-Language Complete Help Guide (`AR / EN / FR / DE / TR / ES`):** Complete Help modal header, all 18 sections, overviews, and individual tweak cards now automatically follow all 6 app languages.
- **Update — Live CPU & NVMe SSD Temperatures:** Added lightweight 5s-cached CPU & NVMe SSD temperature readouts to **Live Monitor** alongside GPU Temp, Wattage (`W`), and Thermal Throttle alerts.
- **Update — Safe `Recycle` Action in Duplicate Files Finder:** Marks the first copy as `Keep` and lets you safely move extra duplicate copies to the Windows Recycle Bin in 1 click.
- **Fixes & Performance:** Auto-invalidate panel cache after **Full Tweak**, **Restore All**, and **Import Profile**; lazy-loaded `HelpModal`, `WhatsNewModal`, and `CommandPalette` with vendor chunk splitting (`-120 kB` smaller main bundle); faster first-time **Network Tweaks** scan; and unified 6-language translations across all `v1.6` labels.

### v1.6.0
- **New — Complete Help & Tweaks Guide Modal (`Help` in Top Bar & `Ctrl+K`):** Searchable two-pane bilingual (Arabic + English) encyclopedia explaining all 18 sections and every single tweak, setting, real impact, and safety guard.
- **New — Instant `0ms` Tab Switching (Universal SWR Panel Cache):** Eliminated repeated scanning waits across all tweaker, cleaner, startup, input, privacy, and repair tabs via instant memory + `localStorage` hydration.
- **New — Per-Game Launch Profiles & 1-Click `Boost & Launch`:** Configure Power Plan, Trim RAM, and Close Browsers per game in **Games Library** and launch boosted in one click.
- **New — `Force Uninstall` & `Orphan Leftover Hunter`:** Force-remove stubborn/broken apps with full 6-category root leftover scan, and discover large orphaned folders left over from apps uninstalled in the past.
- **New — Live Game Server Ping Tester (EU & Middle East):** Measure real Ping & Jitter to **CS2, Valorant, Fortnite, League of Legends, Apex Legends & Warzone** servers inside **Network Tweaks**.
- **New — Gaming Launcher Caches, `WinSxS` Cleanup & Duplicate Files Finder (`> 50 MB`):** Safe Discord/Steam/Epic/Unreal cache cleaning, optional DISM `WinSxS` cleanup, and duplicate large-file detection in **System Cleaner**.
- **New — Right-Click Context Menu Manager, Scheduled Auto-Maintenance & Live Thermal/Wattage Monitor:** Reversibly manage Windows Explorer right-click entries, schedule silent cache + SSD ReTrim maintenance in Settings, and view live GPU Wattage (`W`) & Thermal Throttle alerts in **Live Monitor**.
- **New — `Ctrl+K` Command Palette, Global Toast Notifications & Persistent `App Installer`:** Instant search across tabs/games/actions, live background toasts, persistent `App Installer` state across tab switches, and unified silent PowerShell execution across all tweakers.

### v1.5.0
- **New — Root-Level Deep App Uninstaller (6-Category Scanner):** Stops running app services/processes before removal, executes Win32/MSI/Inno/NSIS/UWP uninstallers cleanly without repeated PowerShell UAC prompts, and deep-scans leftovers across **Folders**, **Temp/Cache**, **Windows Services**, **Registry (`HKCU`/`HKLM`/`WOW6432Node`/`Run`)**, **Shortcuts**, and **Scheduled Tasks**.
- **New — Persistent Background Uninstaller & Sticky Floating Action Bar:** Switching tabs during uninstall or leftover review preserves live progress and all discovered leftovers, plus a floating bottom bar keeps **Uninstall Selected** accessible while scrolling long lists.
- **New — Official SCAR Optimizer Brand Icon:** New metallic gear & lightning icon embedded across Windows `.exe`, Taskbar, Title Bar, System Tray, Sidebar, Splash Screen, and Modals.
- **New — Native Win32 Global Hotkey (`Ctrl+Shift+G`) & Rich System Tray Quick Menu:** Instant Gaming Mode boost even inside fullscreen games, plus tray quick actions for **Gaming Mode**, **SCAR Power Balanced**, and **Clean RAM Now**.
- **New — Smart Game Auto-Booster & Disk Space Analyzer:** Automatically activates **SCAR Gaming Ultimate** + Standby RAM trim on game launch (restoring **SCAR Power Balanced** on exit), plus a Top-10 `C:` folder visualizer in **System Cleaner**.
- **New — Verified SHA-256 Auto-Updater & Post-Format Profile Export/Import (`.scar.json`):** Cryptographically verifies downloaded updates against `SHA256SUMS.txt` before launching, and supports 1-click full PC profile backup/restore in Settings.
- **Update — Complete 6-Language Localization & Fixes:** Full 6-language translations across all panels, fixed **Open Folder** for paths containing spaces (`/select,`), and switched to **EXE-only (`NSIS`)** releases.

### v1.4.1
- **Update — 9-Pillar Full Tweak:** Expanded **Full Tweak** from 6 to 9 toggleable pillars (3×3 grid) by adding **Input & Peripherals**, **Privacy & Power**, and **System Cleaner** with full Plan 1 / Plan 2 / Plan 3 scaling and **Restore All Defaults**.
- **Update — `SCAR Power Balanced` Power Plan:** Added the custom **SCAR Power Balanced** plan for daily **Quiet / Work** mode and **Full Tweak Plan 1**, with 1-click install/activate/remove controls in **Power Studio**.

### v1.4.0
- **New — Input & Display Hub (`Input & Display`):** Reversible 1:1 Raw Mouse curve, fast keyboard repeat, accessibility hotkey disable, safe HID queues, **Live Mouse Polling Rate Tester (`125Hz – 8000Hz`)**, **Live Monitor Hz Test**, `ms-settings:display` shortcut, and full-screen **Dead Pixel Checker**.
- **New — Privacy & Power Hub (`Privacy & Power`):** Individual reversible Windows Privacy & Telemetry toggles + 1-click **SCAR Gaming Ultimate** custom power plan studio.
- **New — Repair & Backups Hub (`Repair & Backups`):** 1-click `SFC /scannow`, `DISM /RestoreHealth`, Microsoft Store `wsreset`, Icon Cache & Network Stack repair, manual Restore Point creation, plus a unified **Backup & Restore Center** across all 8 snapshot buckets & Windows Restore Points.
- **New — Large Files Finder (`> 500 MB`) & Global Hotkey (`Ctrl+Shift+G`):** Safe read-only inspection of the top 20 largest user files inside **System Cleaner**, plus `Ctrl+Shift+G` for instant Gaming Mode + Standby RAM trim.

### v1.3.2
- **Update — Post-Update "What's New" Modal (6 Languages):** Automatically displays release highlights once on the first launch after upgrading, complete with **Try It Now** quick-jump shortcuts, collapsible **Previous Versions** history, and a **What's New** shortcut in Settings (smartly avoiding overlap with the Welcome Modal).

### v1.3.1 (Hotfix)
- **Bug Fix — Duplicate Installations on Update:** Added automatic pre-install integrity verification (`≥ 1 MB`) and silent cleanup of any previous SCAR Optimizer installation (legacy `AppData\Local` EXE, `Program Files` EXE, or MSI) plus duplicate shortcuts and temporary update files during both in-app updates and manual `.exe` installs, while strictly preserving user settings and backup snapshots.

### v1.3.0
- **New — Quick Profile Switcher (`Gaming` / `Streaming` / `Quiet-Work`):** Instant top-bar mode switcher for High/Ultimate Performance + Standby RAM trim (closing heavy browsers in Gaming Mode, protecting OBS & Discord in Streaming Mode, or restoring Balanced thermals in Quiet/Work Mode).
- **New — Startup & Boot Manager (`Startup Manager`):** Scans `HKCU`/`HKLM`/`WOW6432Node` Run keys and Startup folders with boot impact tags, native reversible `StartupApproved` toggle, and hard OS/Driver/SCAR protection.
- **New — Deep Junk & Cache Cleaner (`System Cleaner`):** Previewable cleanup for Windows/User Temp, GPU/DirectX Shader Caches, Windows Update Cache, Crash Dumps, Recycle Bin (optional), and Browser Caches only (passwords, cookies & history 100% safe).
- **New — Before & After Benchmark Report + Can My PC Run It? (`Est. 1080p / 1440p FPS`):** Save a **Before** baseline inside **Full Tweak** to compare real RAM/Process/Score gains after tweaking, plus live hardware-calibrated FPS estimates on every game card in **Games Library**.
- **New — Smart Health Alerts & Drivers/BIOS Health Check:** Automatic alerts in **System Resources** for GPU temp `≥ 85°C`, `C:` `≥ 90%` full, or RAM `≥ 90%`, plus a **Drivers & BIOS Health Check** card with official vendor download links.
- **Performance & UI Fixes:**
  - Dramatically accelerated startup scanning via persistent static hardware cache (`hw_probe_cache.json`), instant `localStorage` hydration (<50ms), parallel Rust threads (`std::thread::scope`), and parallel frontend startup (`Promise.all`).
  - Added `React.lazy()` Code-Splitting across all 14 panels for faster startup and lower RAM usage.
  - Fixed sidebar and top header bar so they remain permanently anchored while scrolling long pages.

### v1.2.2 (Hotfix)
- **Bug Fix — Automatic Administrator Launch (`requireAdministrator`):** Embedded an official Windows Application Manifest requesting Administrator privileges on launch for release builds, permanently resolving update elevation issues (`os error 740`) and eliminating repeated UAC prompts across all optimization pillars.

### v1.2.1 (Hotfix)
- **Bug Fix — Direct In-App Update Elevation (`os error 740`):** Fixed an issue where launching the downloaded `perMachine` `.exe` installer from a non-elevated instance failed with `ERROR_ELEVATION_REQUIRED (os error 740)`; the updater now invokes Windows UAC cleanly (`Start-Process -Verb RunAs` with `CREATE_NO_WINDOW`) and handles UAC cancellation gracefully.

### v1.2.0
- Added **Startup Welcome Modal** (`100% Free` badge, developer credit, Anti-Scam Notice, direct **Contact SCAR on Discord** + **Copy Link** buttons, 5-second auto-close with pause-on-hover, **Don't show again** checkbox, and a **Show Welcome Screen** shortcut in Settings) in all 6 languages.
- Upgraded **Full Tweak** pillar cards to dynamically update per-plan applied/pending counts, progress bars, and expandable per-plan tweak change previews whenever switching between **Plan 1**, **Plan 2**, and **Plan 3**, plus a live pending count on **Apply Full Tweak**.
- Eliminated brief CMD window flashes when opening **Windows Tweaks** and **Full Tweak** (`CREATE_NO_WINDOW` applied across all background PowerShell / `powercfg` calls).
- Hardened Windows installer delivery: switched NSIS installer to **Per-Machine (`C:\Program Files\SCAR Optimizer`)**, optimized Rust release profile (`opt-level = 3`), and tuned frontend build entropy to minimize false-positive antivirus flags.

### v1.1.0
- Added **One-Click Full Tweak (`Full Tweak`)** unified 6-pillar optimizer (**Windows + CPU + RAM + GPU Driver + Storage + Network**) with 3 hardware-guarded plans (`Full Safe Boost`, `Full Pro Gaming`, `Full Extreme Max`), combined estimated improvement percentages, live 6-stage progress bar, toggleable pillar cards, Overall Optimization `%` progress bar, single-UAC **Run as Admin** relaunch, optional **System Restore Point**, one-click **Restore All Defaults**, and confirmed **Restart PC Now**.
- Updated **README** for proprietary closed-source distribution via official GitHub Releases.

### v1.0.0
- Full release of **SCAR Optimizer** with PC resource analysis, multi-launcher + SteamDB game scanning, all-genre direct GPU driver + iGPU fallback graphics tuning, safe backup manager, low-overhead live monitor & background auto-tuner.
- Added 6-language localization (`ar`, `en`, `fr`, `de`, `tr`, `es`) with RTL/LTR support and NSIS pre-install language selection.
- Added **Graphite** UI redesign with **Dark**, **Light**, and **System Default** themes.
- Added **Start with Windows**, **Keep launcher running when closed** (System Tray), and silent minimized startup on Windows boot.
- Added automated hardened Windows installer packaging (`EXE` + `MSI` + `SHA256SUMS.txt`).
- Added **Check for Updates** sidebar menu action with Rust semver checker (`UPDATE_CHECK_URL` ready for GitHub Releases or custom JSON manifests).
- Added **GPU Tweaks** module with native NVIDIA NVAPI DRS, AMD Adrenalin UMD, and Intel Arc driver optimization across 3 hardware-calibrated plans, live thermal/throttle guards, ReBAR & AI driver readiness checks, optional MPO fix, VBIOS-clamped AIB Power Limit slider, and one-click backup/restore.
- Added **Network Tweaks** module with active Ethernet/Wi-Fi detection, concurrent live Gaming Ping/Jitter/DNS benchmark, 3 safe reversible plans (Nagle Off, QoS 0%, EEE/LSO/RSS/Interrupt Moderation, Wi-Fi Anti-Spike Guard), automatic backup/restore, and Winsock repair.
- Added **CPU Tweaks** module with live `powercfg /query` readout, forced HPET (`useplatformclock`) detection & fix, 3 manufacturer-safe plans (Boost Mode, Core Unparking with AMD Dual-CCD X3D lock, Intel Hybrid P-Core scheduling, `Win32PrioritySeparation`, optional Laptop Cool Boost), and one-click backup/restore.
- Added **Windows Tweaks** module with 3 reversible optimization plans (Safe Performance, AI & Bloat Stop, Extreme + Minimal UI), Microsoft Store protection allowlist, official Intel, AMD & NVIDIA CPU + GPU + AIB Board Partner specifications catalogs (`cpu_specs_catalog.json`, `gpu_specs_catalog.json`, `gpu_aib_catalog.json` with PCI Subsystem Vendor ID & live VBIOS power/clock detection), automatic backup snapshots & Restore Point support, Shader/Temp cache cleaner, Auto Pre-Game Boost, and Profile Export/Import.

---

## Author & Credits

- **Created & Developed by:** **scar**
- **Copyright:** `Copyright (c) 2026 scar. All rights reserved.`
- **Discord (Primary):** https://discord.com/users/989509070908174406
- **Discord (Backup):** https://discord.com/users/771828783874572338
