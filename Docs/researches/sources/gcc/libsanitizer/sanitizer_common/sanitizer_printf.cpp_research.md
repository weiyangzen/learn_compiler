# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_printf.cpp

## Purpose
This file implements the sanitizer runtime’s private formatting and printing pipeline. It exists because sanitizer code cannot safely depend on libc `printf` internals while intercepting libc functions itself.

## Important APIs/Data Structures
- Formatting primitives:
  - `AppendChar()`
  - `AppendNumber()`
  - `AppendUnsigned()`
  - `AppendSignedDecimal()`
  - `AppendString()`
  - `AppendPointer()`
- Public formatting/output entrypoints:
  - `VSNPrintf()`
  - `Printf()`
  - `Report()`
  - `internal_snprintf()`
  - `SetPrintfAndReportCallback()`
- Buffering/output helpers:
  - `SharedPrintfCodeNoBuffer()`
  - `SharedPrintfCode()`
  - `CallPrintfAndReportCallback()`
- String builder integration:
  - `InternalScopedString::Append()`
  - `InternalScopedString::AppendF()`
- Output hooks:
  - weak `__sanitizer_on_print`
  - optional `PrintfAndReportCallback`

## Control Flow
1. `VSNPrintf()` parses a deliberately small format language: integer `%d/%u/%x/%X`, `%p`, `%s`, `%c`, and `%%`, with limited width, precision, and length modifier support.
2. Formatting is done manually into a caller buffer using the `Append*` helpers, with strict runtime checks for unsupported specifiers.
3. `SharedPrintfCodeNoBuffer()` first tries a fixed stack buffer, then falls back to an mmap-backed vector if the formatted output does not fit.
4. `Report()` optionally prefixes output with process id and, if configured, executable name; `Printf()` emits the same pipeline without the pid prefix.
5. After raw output, ANSI escape sequences are stripped from the callback copy, then reporting callbacks and log hooks are invoked.
6. `InternalScopedString::AppendF()` repeatedly resizes its internal buffer until `VSNPrintf()` reports success.

## Dependencies
- Includes `sanitizer_common.h`, `sanitizer_flags.h`, and `sanitizer_libc.h`.
- Uses sanitizer utilities such as `RawWrite`, `RemoveANSIEscapeSequencesFromString`, `InternalMmapVector`, `internal_snprintf`, `internal_memcpy`, and `GetProcessName`.
- Depends on `stdarg.h` and only minimal `<stdio.h>` support.

## Integration Points
- This is the common reporting backend for sanitizer diagnostics, fatal reports, and internal string formatting.
- `SetPrintfAndReportCallback()` and weak `__sanitizer_on_print` allow frontends and embedding environments to observe or redirect output.
- `InternalScopedString` makes the formatter reusable for internal message construction without going through OS output every time.

## Risks
- The format language is intentionally incomplete; unsupported formats cause runtime checks rather than graceful fallback.
- Manual number formatting is correctness-sensitive. Signed formatting takes the absolute value of negatives manually, so extreme edge values deserve careful scrutiny during maintenance.
- The callback path receives a color-stripped copy after raw output, so consumers do not see exactly the same bytes that were written to stderr/stdout.
- Because formatting is implemented by hand for safety, small parser mistakes can affect all sanitizer diagnostics globally.

## Test/Build Signals
- Any sanitizer report path depends on this file, so it is exercised broadly in normal runtime use.
- Unit-style coverage should focus on supported format permutations, truncation behavior, width/precision handling, and callback invocation.
- The fallback from stack buffer to mmap-backed buffer is a specific path worth stressing with long diagnostic messages.
