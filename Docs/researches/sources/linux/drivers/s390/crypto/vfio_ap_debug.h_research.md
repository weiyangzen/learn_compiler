# Research: sources/linux/drivers/s390/crypto/vfio_ap_debug.h

## Purpose

This header centralizes VFIO AP debug feature levels and logging macros. It gives the VFIO AP driver a uniform way to write s390 debug feature events without repeating the debug area name or severity values in the implementation files.

## Important APIs/Data Structures

The header defines severity constants `DBF_ERR`, `DBF_WARN`, `DBF_INFO`, and `DBF_DEBUG`, plus `DBF_MAX_SPRINTF_ARGS` for sizing the debug feature buffer. It declares the global `debug_info_t *vfio_ap_dbf_info`, which is allocated and configured by the VFIO AP driver initialization code.

The primary APIs are macro wrappers: `VFIO_AP_DBF`, `VFIO_AP_DBF_ERR`, `VFIO_AP_DBF_WARN`, `VFIO_AP_DBF_INFO`, and `VFIO_AP_DBF_DBG`. Each expands to `debug_sprintf_event(vfio_ap_dbf_info, ...)` with the appropriate severity level.

## Control Flow

There is no runtime control flow in the header beyond macro expansion. Callers include this header, and when they log events the macro writes to the already-registered debug feature area. If the global debug pointer is not initialized, caller-side use would depend on the behavior of the underlying debug facility.

## Dependencies

The only direct dependency is `<asm/debug.h>` for `debug_info_t` and `debug_sprintf_event()`. The debug area itself is owned by `vfio_ap_drv.c`, which calls `debug_register()`, registers the sprintf view, sets the level, and unregisters the area during module exit.

## Integration Points

`vfio_ap_drv.c` defines `vfio_ap_dbf_info` and initializes it. `vfio_ap_ops.c` uses the severity-specific macros for AQIC, PQAP, sharing, and request diagnostics. The macros are part of the internal VFIO AP driver interface declared beside `vfio_ap_private.h`.

## Risks

The macros pass variadic arguments directly to the debug facility, so format and argument count must match, and the count should respect `DBF_MAX_SPRINTF_ARGS`. Since the macros rely on a global debug area pointer, they assume driver initialization has succeeded before operational paths emit diagnostics. The header has no compile-time enforcement of severity usage.

## Test/Build Signals

Build signals are simple: files including this header must see `debug_info_t` and the global declaration. Runtime signals include creation of the `vfio_ap` debug area with the sprintf view and expected messages appearing at the configured debug level. Error-path tests in VFIO AP operations should emit warning or error entries without crashing.
