# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_printf_test.cpp

## Purpose
This test validates sanitizer's internal `snprintf` implementation for formatting correctness and truncation behavior.

## Important APIs/Data Structures
It exercises `internal_snprintf`, sanitizer integer types such as `uptr`, and `SANITIZER_POINTER_FORMAT_LENGTH`. A template helper compares sanitizer formatting with host `snprintf` for selected numeric formats.

## Control Flow
Tests format mixed signed/unsigned/pointer/string values, verify returned lengths, inspect buffer truncation and null termination for string, integer, unsigned, and pointer cases, compare min/max integer formatting to libc, and validate width/zero-padding/precision behavior.

## Dependencies
The file depends on sanitizer common/libc headers, GoogleTest, `<string.h>`, `<limits.h>`, and libc `snprintf` as a reference for supported formats.

## Integration Points
Internal formatting is used for sanitizer reports and diagnostics, often in contexts where using full libc formatting is avoided.

## Risks
Expected pointer formatting is tied to sanitizer's fixed-width pointer format, not necessarily host libc. Windows lacks some `%z` support and is conditionally handled.

## Test/Build Signals
Passing confirms sanitizer internal formatting preserves expected output, length accounting, truncation, and selected libc-compatible numeric behavior.
