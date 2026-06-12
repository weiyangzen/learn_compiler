# Research: sources/linux/drivers/net/wireless/ath/ath10k/Kconfig

## Purpose
This Kconfig file defines ath10k core and bus-specific options for Atheros/Qualcomm 802.11ac devices, plus debugging, debugfs, LEDs, spectral scan, tracing, and DFS certification options.

## Important APIs/Data Structures
- `config ATH10K` enables the ath10k core and selects `ATH_COMMON`, `CRC32`, `WANT_DEV_COREDUMP`, and `ATH10K_CE`.
- `config ATH10K_CE` is the copy-engine support selector.
- Bus options include `ATH10K_PCI`, `ATH10K_AHB`, `ATH10K_SDIO`, `ATH10K_USB`, and `ATH10K_SNOC`.
- Feature options include `ATH10K_DEBUG`, `ATH10K_DEBUGFS`, `ATH10K_LEDS`, `ATH10K_SPECTRAL`, `ATH10K_TRACING`, and `ATH10K_DFS_CERTIFIED`.

## Control Flow
There is no runtime flow. Configuration selects the core, one or more bus transports, and optional diagnostics/features. `ATH10K_AHB` is nested under PCI support because the AHB implementation reuses PCI/CE helper code.

## Dependencies
- Core depends on `MAC80211` and `HAS_DMA`.
- PCI, SDIO, USB, and SNOC transports depend on their respective bus/platform capabilities.
- AHB depends on `ATH10K_PCI`, `OF`, and `RESET_CONTROLLER`.
- SNOC depends on Qualcomm platform symbols and selects power sequencing, SCM, and QMI helpers.
- Spectral scan depends on debugfs and selects `RELAY`; tracing depends on `EVENT_TRACING`; certified DFS depends on `CFG80211_CERTIFICATION_ONUS`.

## Integration Points
- `ath10k/Makefile` consumes these symbols to build core, bus modules, and optional objects.
- `ATH10K_CE` controls inclusion of copy-engine support used by PCI/AHB-style transports.
- Feature symbols affect debugfs, tracing, thermal, LED, WOW, coredump, and spectral support in the ath10k core build.

## Risks
- AHB's dependency on PCI reflects implementation reuse and can surprise config authors expecting a fully independent AHB driver.
- `ATH10K_USB` is marked experimental and explicitly described as work in progress.
- DFS certification is intentionally guarded; enabling it carries regulatory implications.
- Optional diagnostic features alter object composition and need separate build coverage.

## Test/Build Signals
- Build matrix should cover core-only impossible combinations, PCI, AHB, SDIO, USB, and SNOC transports where dependencies are available.
- Debugfs, tracing, spectral, thermal, LED, PM/WOW, and coredump options should be built in representative combinations.
