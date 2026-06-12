# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_printf.cpp

## Purpose
Provides sanitizer-internal formatted printing without relying on libc `printf`, which may be intercepted or unsafe during runtime reporting. It formats a constrained printf dialect, writes messages through sanitizer raw output, dispatches print callbacks, and supports dynamically growing scoped strings.

## Important APIs/Data Structures
- Formatting primitives: `AppendChar`, `AppendNumber`, `AppendUnsigned`, `AppendSignedDecimal`, `AppendString`, and `AppendPointer`.
- Public formatter: `VSNPrintf` implements the supported format subset.
- Output/callback APIs: `SetPrintfAndReportCallback`, weak `__sanitizer_on_print`, `Printf`, `Report`, and `internal_snprintf`.
- Shared output paths: `SharedPrintfCodeNoBuffer` and `SharedPrintfCode`.
- `InternalScopedString::Append` and `InternalScopedString::AppendF` grow sanitizer-owned string buffers.
- Static callback pointer `PrintfAndReportCallback` allows tests or frontends to observe printed messages.

## Control Flow
`VSNPrintf` scans the format string, copies ordinary characters, parses a limited set of flags/width/precision/length modifiers, validates unsupported combinations with raw checks, and dispatches by conversion character. `Printf` and `Report` call shared formatting code; `Report` requests a PID/executable prefix. The shared path first tries a small stack buffer, retries with an `InternalMmapVector` if the message does not fit, writes the final string with `RawWrite`, strips ANSI escapes before callbacks/logging, then invokes `__sanitizer_on_print`, the optional callback, and `LogMessageOnPrintf`.

## Dependencies
- Includes `sanitizer_common.h`, `sanitizer_flags.h`, and `sanitizer_libc.h`.
- Uses C varargs headers and a compatibility `va_copy` definition for older MSVC.
- Depends on sanitizer helpers such as `RAW_CHECK`, `RAW_CHECK_VA`, `CHECK`, `internal_memset`, `internal_strlen`, `internal_memcpy`, `internal_getpid`, `GetProcessName`, `common_flags()`, `RawWrite`, `RemoveANSIEscapeSequencesFromString`, `LogMessageOnPrintf`, and `InternalMmapVector`.

## Integration Points
All sanitizer runtimes use this for diagnostics, reports, fatal messages, and internal string formatting. `Report` integrates with process-identifying output. Go/TSan frontends may override `__sanitizer_on_print`. `internal_snprintf` is used by lower-level code that must avoid libc formatting. `InternalScopedString` is used where reports need incremental construction.

## Risks
- The supported format set is intentionally small: `%d`, `%u`, `%x`, `%X`, `%p`, `%s`, `%c`, and `%%` with limited modifiers. Unsupported libc printf features intentionally crash through raw checks.
- Only left-justified string width is supported; right-justified strings are not implemented.
- `AppendSignedDecimal` negates negative signed values, which is sensitive for the minimum signed integer value even though values are immediately cast to `u64`.
- Callback/logging receives color-stripped output, while raw output receives the original formatted text.
- Reformat retry logic must preserve `va_list` state correctly with `va_copy`.

## Test/Build Signals
Tests should cover formatting for signed/unsigned decimal, hex case, pointer width, null and precision-limited strings, left-justified strings, truncation return values, escaped percent, invalid format rejection, retry with mmap-backed buffers, PID-prefixed `Report`, callback dispatch, ANSI stripping before callbacks, and `InternalScopedString::AppendF` growth behavior.
