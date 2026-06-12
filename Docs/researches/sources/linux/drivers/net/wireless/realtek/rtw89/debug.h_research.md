# Research: sources/linux/drivers/net/wireless/realtek/rtw89/debug.h

## Purpose

`debug.h` is the public debug interface for the rtw89 driver. It declares debug categories, debugfs lifecycle hooks, device logging convenience macros, and conditional debug-message helpers used by the rest of the driver.

## Important APIs/Data Structures

- `enum rtw89_debug_mask` assigns bit positions for debug categories such as TX/RX, RFK, TSSI, TX power, HCI, regulatory, PHY tracking, SER, firmware, Bluetooth coexistence, scan, SAR, state, WoW, channel, ACPI, EDCCA, power save, and unexpected events.
- `enum rtw89_debug_mac_reg_sel` names MAC/BB/IQK/RFC register pages used by the debugfs MAC register dump selector.
- `rtw89_debugfs_init()` and `rtw89_debugfs_deinit()` are real functions only under `CONFIG_RTW89_DEBUGFS`; otherwise they compile to no-op inline functions.
- `rtw89_info()`, `rtw89_info_once()`, `rtw89_warn()`, and `rtw89_err()` wrap device-scoped kernel logging.
- Under `CONFIG_RTW89_DEBUGMSG`, the header exposes `extern unsigned int rtw89_debug_mask`, `rtw89_debug()`, `rtw89_hex_dump()`, and `rtw89_debug_is_enabled()`. Without that option, these helpers compile to no-op or `false`.

## Control Flow

Consumers include this header and call logging helpers without needing to know whether optional debug features were compiled. Debugfs init/deinit calls are safe in common code because the header supplies no-op stubs when debugfs is absent. Debug messages first test `rtw89_debug_mask` against the requested category; hex dumps and enabled checks use the same mask. Normal info/warn/error messages always go through the underlying `dev_*` logging macros.

## Dependencies

The header includes `core.h` for `struct rtw89_dev` and driver-wide types. It depends on Linux bit macros such as `BIT()` and on kernel logging/hex-dump facilities available through the surrounding kernel headers included by `core.h` or translation units using this header.

## Integration Points

`debug.c` implements the declared debugfs and debug-message functions. Other rtw89 modules include this header to produce category-filtered debug messages, dump firmware/eFuse buffers, check whether expensive debug work is enabled, and report device-scoped warnings or errors. The MAC register selector enum is shared with debugfs code that parses user selection values and chooses register-page ranges.

## Risks

The debug mask uses `BIT(31)` for `RTW89_DBG_UNEXP`, so consumers must keep the mask as an unsigned type to avoid signed overflow surprises. Category additions must not reuse bit positions or exceed the module parameter width. Because the no-op stubs silently discard debugfs or debug-message calls, code must not depend on side effects from debug helpers when the corresponding Kconfig option is disabled.

## Test/Build Signals

The key build signal is successful compilation with all four combinations of `CONFIG_RTW89_DEBUGFS` and `CONFIG_RTW89_DEBUGMSG`. Runtime checks with debug messages enabled should show that setting the `debug_mask` module parameter gates `rtw89_debug()` and `rtw89_hex_dump()` output by category, while normal `rtw89_warn()` and `rtw89_err()` remain unaffected.
