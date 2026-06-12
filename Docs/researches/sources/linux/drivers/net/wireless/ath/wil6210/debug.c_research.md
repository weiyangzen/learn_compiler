# Research: sources/linux/drivers/net/wireless/ath/wil6210/debug.c

## Purpose
`debug.c` centralizes wil6210 formatted logging helpers. It sends messages to the netdev logging subsystem and mirrors them into wil6210 tracepoints when tracing support is compiled in.

## Important APIs and Data Structures
- `__wil_err()` logs an error and emits `trace_wil6210_log_err()`.
- `__wil_err_ratelimited()` is the rate-limited error variant guarded by `net_ratelimit()`.
- `wil_dbg_ratelimited()` is the rate-limited debug variant using `netdev_dbg()` and `trace_wil6210_log_dbg()`.
- `__wil_info()` logs informational messages and emits `trace_wil6210_log_info()`.
- `wil_dbg_trace()` emits only the debug tracepoint without a netdev log.
- All functions use `struct va_format` to pass the original format string and argument list to printk-style and tracepoint consumers.

## Control Flow
- Each helper initializes a `va_list`, wraps it in `va_format`, logs and/or traces it, then calls `va_end()`.
- Rate-limited helpers return immediately when `net_ratelimit()` denies the message.
- The helpers access `wil->main_ndev` for netdev-scoped logging.

## Dependencies
- Includes `wil6210.h` for driver state and logging declarations.
- Includes `trace.h` for tracepoint functions.
- Uses kernel `netdev_err`, `netdev_info`, `netdev_dbg`, `net_ratelimit`, `va_list`, and `struct va_format`.

## Integration Points
- These functions back logging macros used across wil6210 source files.
- Trace output integrates with the optional tracing object selected in the Makefile by `CONFIG_WIL6210_TRACING`.
- Netdev logs are associated with `wil->main_ndev`, making messages visible under the network device context.

## Risks
- `wil` and `wil->main_ndev` must be valid; logging during early init or late teardown can dereference invalid state if callers are careless.
- `va_list` is consumed by both netdev logging and tracepoint calls through `va_format`; the current sequence relies on supported kernel formatting behavior.
- Rate limiting suppresses repeated diagnostics, which can hide high-frequency failures during debugging.

## Test and Build Signals
- Build signals include tracepoint prototype availability and logging macro declarations.
- Runtime signals are visible netdev error/info/debug logs and matching trace events.
- Rate-limited functions can be exercised by repeated failures to confirm suppression and eventual logging behavior.
