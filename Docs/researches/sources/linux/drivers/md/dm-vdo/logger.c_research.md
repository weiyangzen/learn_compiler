# Research: sources/linux/drivers/md/dm-vdo/logger.c

## Purpose
`logger.c` implements VDO logging helpers that format kernel log messages with module, interrupt, process, kernel-thread, or device-instance context. It also provides strerror-style logging, backtraces, and a short pause helper to let logs drain.

## Important APIs and Data Structures
- Global `vdo_log_level` controls filtering and is read through `vdo_get_log_level()`.
- Public functions include `vdo_log_embedded_message()`, `vdo_vlog_strerror()`, `__vdo_log_strerror()`, `vdo_log_backtrace()`, `__vdo_log_message()`, and `vdo_pause_for_logger()`.
- `emit_log_message_to_kernel()` maps VDO priorities to `pr_crit`, `pr_err`, `pr_warn`, `pr_info`, `pr_debug`, or `printk`.
- `emit_log_message()` chooses the final prefix based on interrupt context, thread device ID, VDO-owned kernel thread name, or generic process name.

## Control Flow
- `vdo_get_log_level()` clamps invalid global log levels back to `VDO_LOG_DEFAULT`.
- Log calls build `va_format` descriptors, copy `va_list` values safely, and call the common emitter.
- Error logging formats the primary message and appends `uds_string_error(errnum)` plus numeric error code.
- Backtrace logging calls `dump_stack()` only when the priority passes the current log level.

## Dependencies
- Kernel dependencies: `current`, interrupt-context helpers, `printk`, `pr_*`, `dump_stack()`, and `fsleep()`.
- VDO dependencies: `errors` for max error buffer and string conversion, `thread-device` for device IDs, and `thread-utils`.

## Integration Points
- Logging macros in `logger.h` route normal module logs here.
- Assertion handling in `permassert.c` uses embedded logging plus backtrace.
- Many modules rely on `vdo_log_*_strerror()` returning the original error code for compact return paths.

## Risks
- Prefix logic depends on thread naming and `vdo_get_thread_device_id()` being valid in the current context.
- Excessive high-priority logging from hot paths can still flood logs unless callers use the ratelimit macro.
- `vdo_pause_for_logger()` is a timing workaround and should not be used in atomic contexts.

## Test/Build Signals
- Build requires kernel logging APIs and VDO error-string support.
- Tests or manual probes should validate priority filtering, invalid log-level reset, interrupt-context prefixes, device-thread prefixes, strerror formatting, and assertion backtrace output.
