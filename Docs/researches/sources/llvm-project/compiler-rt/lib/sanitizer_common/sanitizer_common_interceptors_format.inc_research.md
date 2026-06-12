# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_format.inc

## Purpose
This include file implements shared printf/scanf format-string analysis for sanitizer interceptors. It does not perform formatting itself; it walks format directives so interceptors can mark argument memory as read or written for tools such as ASan, MSan, and TSan.

## Important APIs/data structures
Important helpers include `parse_number`, `maybe_parse_param_index`, `maybe_parse_length_modifier`, `format_get_char_size`, and `format_get_value_size`. `ScanfDirective` records assignment suppression, allocation modifiers, field width, length modifier, conversion specifier, and positional argument metadata. Under `SANITIZER_INTERCEPT_PRINTF`, `PrintfDirective` records width and precision arguments plus conversion metadata. `scanf_common` and `printf_common` are the main reusable entry points.

## Control flow
`scanf_common` first marks the format string as read, then repeatedly calls `scanf_parse_next`. For each supported non-suppressed directive, it computes the destination size, consumes the next `va_arg`, decrements the remaining input count for real input conversions, and reports the target range as written. Allocation forms such as `%ms` also report the allocated buffer. `printf_common` similarly parses directives, skips dynamic width or precision scalar arguments, reports `%n` destinations as written, reports string arguments as read, and skips scalar arguments according to computed promoted sizes.

## Dependencies
The file depends on sanitizer internal libc helpers, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `Report`, `CHECK`, `SanitizerToolName`, `wchar_t`, and platform macros such as `SANITIZER_GLIBC` and `SANITIZER_INTERCEPT_PRINTF`.

## Integration points
It is included by common libc interceptors that already define the interceptor macros and call `scanf_common` or `printf_common` from wrappers around formatted I/O APIs.

## Risks
Positional arguments are explicitly unsupported and stop analysis. Wide-string size handling is incomplete in places. GNU `%a` allocation syntax is ambiguous with POSIX floating conversions, so the implementation uses conservative handling and may give up on uncertain patterns. Incorrect size calculation would directly affect false positives or missed memory checks.

## Test/build signals
Build coverage depends on platforms enabling formatted I/O interceptors. Relevant test signals are sanitizer interceptor tests for `printf`, `scanf`, GNU allocation modifiers, `%n`, dynamic width/precision, malformed formats, and platform-specific conversion specifiers such as glibc binary integer formats.
