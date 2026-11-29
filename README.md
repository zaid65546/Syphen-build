
# Syphen Build

Custom AMD-patched build of the Victory and neptune runtime and RDNA2-to-DXIL translation layer (`victory`, `victory-shader`, and `victory-gpu`), configured for native Wave64 execution on AMD RDNA2+ graphics hardware.

## Features

- **Native AMD Wave64 Shader Compilation:** Emits native `WaveSize(64)` DXIL shaders on AMD RDNA2 GPUs (such as the Radeon RX 6950 XT), bypassing Wave32 LDS-splitting and paired-lane fallback paths.
- **Configurable Runtime (`victory.toml`):** Driven by `victory.toml` (templated from `victory.example.toml`) for graphics, memory, and executable launch parameters.
- **Automated Launch Script (`play.ps1`):** Configures `VICTORY_*` environment variables and launches the target executable through `tools\victory.exe`.
- **Wave Lowering Diagnostics:** Supports `VICTORY_WAVE_WHY=1` to log shader wave-lowering decisions to `stderr`.

## Repository Layout

- `crates/` — Core Rust workspace crates (`victory`, `victory-shader`, `victory-gpu`)
- `tools/victory.exe` — Compiled release runtime binary
- `victory.toml` — Active runtime configuration
- `victory.example.toml` — Default configuration template
- `play.ps1` — PowerShell environment and launch script

## Prerequisites

- **OS:** Windows 10 / 11 (x64)
- **GPU:** DirectX 12 capable GPU (AMD RDNA2 / native Wave64 recommended)
- **Toolchain (for building from source):** Rust (`cargo` / `rustc`) and PowerShell

## Quick Start

1. **Clone the repository:**
   ```powershell
   git clone [https://github.com/zaid65546/Syphen-build.git](https://github.com/zaid65546/Syphen-build.git)
   cd Syphen-build
   ```

2. **Configure `victory.toml`:**
   If `victory.toml` is not already configured for your setup, copy `victory.example.toml` to `victory.toml` and update your target executable path and runtime settings.

3. **Build from source (optional):**
   If you modify any crate under `crates/`, rebuild the release binary and copy it into `tools\`:
   ```powershell
   cargo build --release -p victory
   Copy-Item target\release\victory.exe tools\victory.exe -Force
   ```

4. **Run:**
   ```powershell
   .\play.ps1
   ```

## Environment Variables

| Variable | Description |
| :--- | :--- |
| `VICTORY_WAVE_WHY=1` | Prints shader wave-lowering diagnostics to `stderr`. |
| `VICTORY_WAVE_PAIRS` | Controls paired-lane wave emulation (Wave32 hosts only; skipped when `host_max_wave() == 64`). |
| `VICTORY_WAVE_LOCAL` | Controls local wave lowering mode (`0` or `idiom`, Wave32 hosts only). |
| `VICTORY_WAVE_WIDE` | Toggles wide wave lowering (`0` or `1`, Wave32 hosts only). |
| `VICTORY_WAVE_OWN_BITS` | Toggles wave ownership bit tracking (`0` to disable, Wave32 hosts only). |
| `VICTORY_WAVE_DEEP_SKIPS` | Toggles deep skip wave optimization (`0` to disable, Wave32 hosts only). |
| `VICTORY_WAVE_LDS_LOOSE` | Toggles loose LDS synchronization on Wave32 hosts (`0` to disable). |
