# Research: sources/linux/drivers/net/wireless/ti/Kconfig

## Purpose
This Kconfig file defines the top-level Texas Instruments wireless vendor menu and includes the TI wireless driver families beneath it.

## Important APIs/Data Structures
- `config WLAN_VENDOR_TI` is a boolean menu gate named "Texas Instrument devices" with default `y`.
- Conditional `source` lines include `wl1251`, `wl12xx`, `wl18xx`, and finally `wlcore` Kconfig files.

## Control Flow
When `WLAN_VENDOR_TI` is enabled, Kconfig exposes the TI-specific driver options. When disabled, the nested source files are skipped by the configurator. `wlcore` is sourced last because the file comments say it carries automatic dependencies.

## Dependencies
This file depends on the kernel Kconfig language and relative paths under `drivers/net/wireless/ti/`. It does not itself depend on MAC80211 or bus symbols; those are handled by child Kconfig files.

## Integration Points
- Controls whether WL1251 options from `ti/wl1251/Kconfig` are visible.
- Aligns with `ti/Makefile`, which descends into TI subdirectories according to concrete driver config symbols.

## Risks
- The menu text says "Texas Instrument" rather than "Texas Instruments"; cosmetic only.
- Moving or renaming child driver directories requires matching `source` updates.
- Disabling the vendor gate hides all TI options but does not directly affect already-selected lower-level symbols outside normal Kconfig resolution.

## Test/Build Signals
- `make menuconfig` or `nconfig` should show the TI vendor menu by default.
- Kconfig parsing should succeed and expose child WL1251/WL12XX/WL18XX/WLCORE options when enabled.
