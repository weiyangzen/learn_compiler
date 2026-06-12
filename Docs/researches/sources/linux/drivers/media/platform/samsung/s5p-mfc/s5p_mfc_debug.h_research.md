# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_debug.h

## Purpose
`s5p_mfc_debug.h` provides logging macros for the MFC driver, including level-gated debug output, entry/leave traces, error logs, rate-limited errors, and info logs.

## Important APIs/Data Structures
The header declares `extern int mfc_debug_level` when `DEBUG` is enabled. Important macros are `mfc_debug(level, fmt, args...)`, `mfc_debug_enter()`, `mfc_debug_leave()`, `mfc_err()`, `mfc_err_limited()`, and `mfc_info()`. The macros include function name and line number in printk output.

## Control Flow
`mfc_debug()` conditionally emits logs when `mfc_debug_level >= level`. Error and info macros always print, except `mfc_err_limited()` is rate-limited by printk infrastructure.

## Dependencies
It depends on kernel printk levels and on `mfc_debug_level` being defined by `s5p_mfc.c` as a module parameter.

## Integration Points
All listed MFC implementation files use these macros for diagnostics in probe, open/release, queue operations, firmware setup, command issue, IRQ handling, and error recovery.

## Risks
`#define DEBUG` is unconditional in the header, so debug code is always compiled in and controlled only by runtime level. Heavy debug levels can produce high-volume kernel logs in frame/IRQ paths. The macros use raw `printk` rather than device-scoped `dev_*`, so logs may be less structured for multi-device systems.

## Test/Build Signals
Build signals include no missing `mfc_debug_level` definition. Runtime signals are controllable logging through the `debug` module parameter and rate-limited repeated dequeue/error messages.
