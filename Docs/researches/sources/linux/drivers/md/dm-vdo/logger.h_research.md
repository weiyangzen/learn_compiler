# Research: sources/linux/drivers/md/dm-vdo/logger.h

## Purpose
`logger.h` defines VDO log priority constants, module-name defaults, ratelimited logging macro support, strerror logging wrappers, basic message macros, and exported logging functions.

## Important APIs and Data Structures
- Priority enum maps VDO names to kernel log levels from emerg through debug.
- `vdo_log_level` is an exported global with default `VDO_LOG_INFO`.
- `VDO_LOGGING_MODULE_NAME` combines device-mapper naming with the `vdo` prefix.
- Macros include `vdo_log_ratelimit()`, `vdo_log_strerror()`, priority-specific strerror wrappers, `vdo_log_message()`, and priority-specific message wrappers.
- Functions include `vdo_get_log_level()`, `vdo_log_embedded_message()`, `vdo_log_backtrace()`, `__vdo_log_strerror()`, `vdo_vlog_strerror()`, `__vdo_log_message()`, and `vdo_pause_for_logger()`.

## Control Flow
- Most users call macros such as `vdo_log_error()` or `vdo_log_warning_strerror()`, which fill in the standard module name and delegate to implementation functions.
- `vdo_log_ratelimit()` wraps any logging function with a static Linux ratelimit state at the call site.

## Dependencies
- Includes kernel logging levels, module support, ratelimit support, and device-mapper prefix definitions.
- Relies on varargs printf checking attributes for compile-time format validation.

## Integration Points
- Shared by nearly every VDO module for consistent kernel log output.
- Supports assertions and status-return helpers that log while returning an error code.

## Risks
- Macro wrappers evaluate arguments only inside the logging call, but users still need side-effect caution with variadic macros.
- The standard module name is fixed for VDO; custom module strings require direct lower-level calls.

## Test/Build Signals
- Compile-time format warnings are an important signal because functions carry `__printf` annotations.
- Runtime validation should include ratelimited logs and all priority wrappers.
