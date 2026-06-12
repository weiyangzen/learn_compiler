# Research: sources/linux/drivers/net/wireless/ath/ath12k/debug.h

## Purpose

`debug.h` declares ath12k logging and debug-mask interfaces. It defines subsystem debug bits, warning macros, exported module parameters, and compile-time stubs for disabled debug builds.

## Important APIs and Data Structures

`enum ath12k_debug_mask` defines bit masks for AHB, WMI, HTC, DP/HTT, MAC, boot, QMI, data, management, regulatory, testmode, HAL, PCI, DP TX/RX, WOW, CE, and all-debug categories. Public logging declarations include `ath12k_info()`, `ath12k_err()`, `__ath12k_warn()`, optional `__ath12k_dbg()`, and optional `ath12k_dbg_dump()`.

Macros `ath12k_warn()`, `ath12k_hw_warn()`, `ath12k_dbg()`, and `ath12k_generic_dbg()` provide caller-facing logging. External variables `ath12k_debug_mask` and `ath12k_ftm_mode` are defined in `core.c`.

## Control Flow

`ath12k_dbg()` evaluates the requested mask once, checks it against the global debug mask, and calls `__ath12k_dbg()` only when enabled. When `CONFIG_ATH12K_DEBUG` is disabled, debug and dump functions are inline no-ops, so callers compile without runtime debug output.

## Dependencies

The header includes `trace.h` and uses kernel format attributes, `struct device`, `struct ath12k_base`, and `size_t`. Most type definitions are supplied by including contexts.

## Integration Points

Every listed implementation file uses ath12k logging helpers for boot, CE, WMI, debugfs, recovery, and error reporting. Module parameters in `core.c` expose `debug_mask` and `ftm_mode` to userspace. Trace integration is included by header but not completed in the listed debug implementation.

## Risks

Because `ath12k_dbg()` is a macro, arguments after the mask are not evaluated unless the mask is enabled, which is desirable but can hide side effects if callers misuse it. Debug category values are part of user-visible module parameter behavior. Disabled-debug stubs can hide format-string coverage for debug-only paths unless builds test both configurations.

## Test and Build Signals

Compile with and without `CONFIG_ATH12K_DEBUG` to validate declarations and stubs. Runtime tests can set `debug_mask` to specific categories and verify that only matching output appears. Warning macros should be checked for valid `ab->dev` or `ah->dev` pointers in all call sites.
