# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_format_interceptor_test.cpp

## Purpose
This file tests the format-string analysis used by sanitizer common interceptors for `scanf` and `printf` families.

## Important APIs/Data Structures
It includes `sanitizer_common_interceptors_format.inc` with local interceptor range macros that record argument sizes into `std::vector<unsigned>`. It exercises `scanf_common` and `printf_common`, with constants for platform type widths such as `I`, `Z`, `L`, `LL`, `LC`, `D`, `LD`, `F`, and `P`.

## Control Flow
Helper functions invoke the common format analyzers with varargs and verify the number and size of memory ranges reported. Tests cover integer, floating, string, scanset, wide-character, assignment-suppression, `%n`, GNU allocation extensions, partial scanf results, indexed printf arguments, dynamic width/precision, and errno-style `%m` handling.

## Dependencies
The test depends on interception headers, sanitizer common/libc helpers, GoogleTest, wide-character libc declarations, and platform libc behavior such as glibc `%b` support.

## Integration Points
Format interceptors feed sanitizer shadow-memory checks by marking which variadic arguments are read or written. Correct size inference is critical for intercepted libc calls.

## Risks
The test encodes conservative behavior for ambiguous `%a` GNU allocation versus floating conversions. Some paths are libc-specific, and not all dynamic precision or wide string behaviors are fully implemented.

## Test/Build Signals
Passing signals that common format parser callbacks report expected argument ranges for representative scanf/printf formats in the sanitizer unit tests.
