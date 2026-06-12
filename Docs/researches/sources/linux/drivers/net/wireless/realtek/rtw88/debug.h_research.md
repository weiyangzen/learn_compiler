# Research: sources/linux/drivers/net/wireless/realtek/rtw88/debug.h

## Purpose
`debug.h` declares rtw88 debug categories, debugfs entry points, and logging helpers. It centralizes compile-time behavior so callers can invoke debugfs and debug logging APIs regardless of whether debug support is enabled.

## Important APIs/Data Structures
- `enum rtw_debug_mask` defines bit masks for PCI, TX, RX, PHY, firmware, efuse, coexistence, RF calibration, regulatory, power-save, beamforming, WoW, CFO, path diversity, adaptivity, hardware scan, state, SDIO, USB, unexpected events, and all categories.
- `rtw_debugfs_init()`, `rtw_debugfs_deinit()`, and `rtw_debugfs_get_simple_phy_info()` are available only under `CONFIG_RTW88_DEBUGFS`; otherwise init/deinit are no-op inline functions.
- `rtw_dbg()` and `rtw_dbg_is_enabled()` are available only under `CONFIG_RTW88_DEBUG`; otherwise they compile to no-op/false.
- `rtw_info()`, `rtw_warn()`, and `rtw_err()` wrap the device logging macros against `rtwdev->dev`.

## Control Flow
The header uses preprocessor branches to preserve call sites while removing debug behavior from non-debug builds. Debugfs initialization calls collapse to no-ops when debugfs is disabled. Mask checks collapse to `false` when debug logging is disabled, allowing callers such as firmware dump code to skip expensive register reads.

## Dependencies
The header assumes `struct rtw_dev` is visible to including translation units and relies on kernel device logging macros. It exports categories consumed by `debug.c`, `efuse.c`, `fw.c`, `mac.c`, and `mac80211.c`.

## Integration Points
Every listed implementation file can use `rtw_dbg()`, `rtw_err()`, or `rtw_warn()` without caring about the build option. `fw.c` specifically uses `rtw_dbg_is_enabled()` before dumping firmware debug registers. `debug.c` provides the real implementations matching this header.

## Risks
Because `rtw_dbg_is_enabled()` references `rtw_debug_mask` in debug builds, that global must exist in the broader build. The no-op variants intentionally discard format arguments at runtime, but format checking for `rtw_dbg()` only applies to the real declaration under `CONFIG_RTW88_DEBUG`.

## Test/Build Signals
Important build signals are clean compilation with each combination of `CONFIG_RTW88_DEBUGFS` and `CONFIG_RTW88_DEBUG`, no unresolved `rtw_debug_mask` references in debug builds, and no unused-function issues in non-debug builds. Runtime signal is masked logging appearing only for enabled categories.
