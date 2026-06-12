# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/debug.h

## Purpose
This header declares brcmsmac logging and debugfs interfaces and defines convenience logging macros used across the driver.

## Important APIs/Data Structures
It declares `__brcms_info()`, `__brcms_warn()`, `__brcms_err()`, `__brcms_crit()`, and conditionally `__brcms_dbg()`. It maps `brcms_info/warn/err/crit` and category-specific `brcms_dbg_*` macros to device-aware logging. It declares debugfs lifecycle functions for module and per-driver setup/teardown.

## Control Flow
The macros wrap calls with the current core device and, for debug categories, pass `__func__` and a message-level bit. When neither `CONFIG_BRCMDBG` nor `CONFIG_BRCM_TRACING` is enabled, the inline `__brcms_dbg()` stub compiles debug calls away.

## Dependencies
It depends on Linux device types, format-checking attributes, Broadcom debug level constants from shared headers, and `struct brcms_pub` for debugfs functions.

## Integration Points
All brcmsmac implementation files use these macros for consistent logging. `debug.c` provides the function bodies and debugfs implementation. Trace headers receive messages through the logging wrappers.

## Risks
Macros assume `core` is non-null and has a valid embedded `dev`. Format attributes must match function parameter positions. Conditional debug stubbing means debug side effects in arguments should be avoided.

## Test/Build Signals
Build with `CONFIG_BRCMDBG`, `CONFIG_BRCM_TRACING`, both, and neither validates conditional declarations. Runtime validation includes expected device-prefixed logs, debug-level filtering, and debugfs lifecycle behavior.
