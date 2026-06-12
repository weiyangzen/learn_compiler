# Research: sources/linux/drivers/net/wireless/ath/ath11k/debug.c

## Purpose
`debug.c` implements ath11k logging helpers and debug dump support. It centralizes info/error/warning printing, tracepoint emission, debug-mask-gated debug logging, and hex dumping of buffers when `CONFIG_ATH11K_DEBUG` is enabled.

## Important APIs and data structures
- `ath11k_info()`, `ath11k_err()`, and `ath11k_warn()` wrap `dev_info`, `dev_err`, and rate-limited `dev_warn` while also emitting ath11k trace log events.
- `__ath11k_dbg()` prints debug messages when `ath11k_debug_mask` includes the requested mask and always emits the debug tracepoint when called.
- `ath11k_dbg_dump()` optionally prints a 16-byte-per-line hex dump and emits a dump tracepoint.
- All functions operate on `struct ath11k_base *ab` to access the underlying `struct device`.

## Control flow
Non-debug severity helpers format variadic arguments into `struct va_format`, print to the device log, trace, and return. Under `CONFIG_ATH11K_DEBUG`, the debug helper checks the global mask before printing but still traces. Buffer dumps first print an optional message, then iterate over the buffer in 16-byte chunks, format each line with `hex_dump_to_buffer()`, print it, and emit a trace dump.

## Dependencies
The file depends on Linux export and vmalloc-related headers, `core.h` for `struct ath11k_base`, `debug.h` for prototypes and masks, and trace definitions included through `debug.h`.

## Integration points
Every file in this work item uses these helpers for diagnostics. `core.c` exports and controls the `ath11k_debug_mask` module parameter, while `debug.h` provides the `ath11k_dbg()` macro that decides whether to call `__ath11k_dbg()`.

## Risks
`ath11k_warn()` is rate-limited, which can suppress repeated warnings during tight failure loops. Debug dumps can be expensive or leak sensitive firmware/network data when masks are enabled, especially CFR dumps. The debug functions are exported, so format-string correctness and `__printf` annotations in the header are important.

## Test/build signals
Build with and without `CONFIG_ATH11K_DEBUG`. Runtime signals include normal device logs, tracepoint data, debug output gated by `debug_mask`, and correctly formatted buffer dumps when `ATH11K_DBG_*` masks are enabled.
