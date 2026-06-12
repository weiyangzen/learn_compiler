# Research: sources/linux/drivers/md/dm-vdo/permassert.c

## Purpose
`permassert.c` implements VDO assertion failure reporting. It logs a formatted assertion error, emits a backtrace, and returns the standard assertion failure status code.

## Important APIs and Data Structures
- Public function: `vdo_assertion_failed(const char *expression_string, const char *file_name, int line_number, const char *format, ...)`.
- Uses varargs to combine caller-provided context with the failed expression, source file, and line.
- Returns `UDS_ASSERTION_FAILED`.

## Control Flow
- Assertion macros in `permassert.h` call this function when an expression is false.
- The function starts a `va_list`, calls `vdo_log_embedded_message()` with an assertion prefix and suffix, emits `vdo_log_backtrace(VDO_LOG_ERR)`, ends the varargs, and returns the error code.

## Dependencies
- Depends on `errors.h` for `UDS_ASSERTION_FAILED`.
- Depends on `logger.h` for embedded log formatting and backtrace emission.

## Integration Points
- Used throughout VDO by `VDO_ASSERT()` and `VDO_ASSERT_LOG_ONLY()`.
- The return-code style lets callers propagate assertion failures without crashing the kernel.

## Risks
- Assertions log and return; they do not halt execution. Callers using `VDO_ASSERT_LOG_ONLY()` must ensure subsequent code is still safe after a failed invariant.
- Backtrace emission can be noisy if an assertion is in a frequently repeated path.

## Test/Build Signals
- Build requires logger and error-code symbols.
- Tests should confirm formatted assertion messages include expression/file/line, backtrace is attempted, and return value is `UDS_ASSERTION_FAILED`.
