# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_format.inc

## Purpose
This include file centralizes format-string parsing for sanitizer `scanf` and `printf` interceptors. Its job is not to perform I/O; it predicts which variadic arguments or pointees a formatted call will read or write so the surrounding sanitizer can mark memory accesses accurately.

## Important APIs/Data Structures
`parse_number`, `maybe_parse_param_index`, and `maybe_parse_length_modifier` are the low-level scanners. `FormatStoreSize` provides sentinel sizes such as `FSS_STRLEN`, `FSS_WCSLEN`, and `FSS_INVALID`. `ScanfDirective` and `PrintfDirective` capture one parsed directive at a time, and `scanf_parse_next`/`printf_parse_next`, `scanf_get_value_size`/`printf_get_value_size`, and `scanf_common`/`printf_common` implement the main analysis.

## Control Flow
Each common helper walks the format string left to right, skipping plain text until it reaches `%`. It parses flags, widths, precision, length modifiers, and conversion specifiers, then computes the pointee size or scalar size implied by that directive. `scanf_common` consumes output arguments and marks their target buffers writable, including dynamically allocated `%m` cases. `printf_common` consumes width/precision arguments and then either skips scalars with `SKIP_SCALAR_ARG` or marks string arguments as readable.

## Dependencies
The file depends on sanitizer internal libc helpers such as `internal_atoll`, `internal_strlen`, `internal_wcslen`, `internal_memset`, and `internal_strchr`, plus runtime reporting through `Report` and `SanitizerToolName`. It also relies on the including interceptor translation unit to define `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, and the entry/real-call macros.

## Integration Points
This is an include-only component used by tool-specific formatted I/O interceptors in `sanitizer_common`. The including runtime supplies the actual interceptor wrappers and uses these helpers to turn parsed directives into memory-range annotations before or after calling the real libc function.

## Risks
The parser intentionally stops on unsupported cases instead of trying to emulate every libc extension. Positional `scanf` arguments are explicitly unsupported, GNU `%a...` handling is ambiguous and guarded conservatively, and the `FSS_WCSLEN` path in `scanf_common` still carries a `FIXME` that collapses unknown wide string lengths to zero. Any divergence from real libc parsing can translate into missed or over-approximated memory annotations.

## Test/Build Signals
The file is gated by surrounding runtime feature macros such as `SANITIZER_INTERCEPT_PRINTF`, and it exposes no standalone entry point. Its main built-in validation signal is warning output for unexpected format specifiers or argument sizes, which indicates a parser/runtime mismatch rather than a hard compile failure.
