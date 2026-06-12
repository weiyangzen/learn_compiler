# Research: sources/linux/drivers/net/wireless/ath/ath12k/debug.c

## Purpose

`debug.c` implements ath12k logging helpers and optional debug dump output. It wraps kernel device logging with ath12k-specific exported functions and gates verbose debug output through `ath12k_debug_mask`.

## Important APIs and Data Structures

Exported functions are `ath12k_info()`, `ath12k_err()`, `__ath12k_warn()`, and, when `CONFIG_ATH12K_DEBUG` is enabled, `__ath12k_dbg()` and `ath12k_dbg_dump()`. The code uses `struct va_format`, `va_list`, `struct ath12k_base`, and `enum ath12k_debug_mask`.

## Control Flow

Info and error helpers format variadic arguments and call `dev_info()` or `dev_err()` on `ab->dev`. Warning output uses `dev_warn_ratelimited()` with a raw `struct device`. Debug output checks configuration at compile time and uses `dev_printk(KERN_DEBUG, ...)` when a base is available, or global `printk()` when called without a base. `ath12k_dbg_dump()` checks the runtime mask, optionally prints a header message, then emits a hex dump in 16-byte chunks.

## Dependencies

The file depends on `core.h`, `debug.h`, kernel varargs formatting, device logging, and `hex_dump_to_buffer()`. It assumes `ath12k_debug_mask` is defined by `core.c` and visible through `debug.h`.

## Integration Points

All ath12k subsystems use these helpers through macros in `debug.h`. `ath12k_dbg_dump()` is used by firmware/board parsing paths to inspect binary payloads when boot debug is enabled. Warning macros in `debug.h` route base and hardware warnings to `__ath12k_warn()`.

## Risks

Verbose dumps can expose binary firmware or board data in logs when debug masks are enabled. `ath12k_dbg_dump()` performs pointer arithmetic on `const void *`, which relies on compiler support common in the kernel. Debug output without a base uses global printk and loses device context. The TODO comments indicate tracepoint integration is not implemented here.

## Test and Build Signals

Build coverage should include both `CONFIG_ATH12K_DEBUG` enabled and disabled. Runtime signals include correctly prefixed device logs, ratelimited warnings, debug-mask-gated output, and readable hex dumps. Tests should verify that disabled debug builds compile callers into stubs and that dynamic `debug_mask` changes affect output.
