# Research: sources/llvm-project/libc/test/src/stdio/vsprintf_test.cpp

## Purpose
This file tests `LIBC_NAMESPACE::vsprintf`, the unbounded buffer `va_list` variant of `sprintf`, using a shortened subset of shared printf cases.

## Important APIs/data structures
The primary API is `vsprintf(char *, const char *, va_list)`. The helper `call_vsprintf` creates a `va_list` from ordinary varargs. Stack buffers store formatted C strings.

## Control flow
The tests format a literal string, percent conversions, and character conversions with fixed and dynamic widths. Each call checks the returned character count and exact buffer contents.

## Dependencies
The file includes `src/stdio/vsprintf.h` and the unit test framework.

## Integration points
The file verifies that the same formatting behavior covered by `sprintf_test.cpp` is reachable through `va_list` argument passing for the unbounded string writer.

## Risks
The buffer is caller-sized and the file does not test overflow prevention because `vsprintf` has no size parameter. Coverage is intentionally narrower than the main `sprintf` test suite.

## Test/build signals
The `LlvmLibcVSPrintfTest` cases pass when `vsprintf` handles basic varargs formatting and returns correct counts.
