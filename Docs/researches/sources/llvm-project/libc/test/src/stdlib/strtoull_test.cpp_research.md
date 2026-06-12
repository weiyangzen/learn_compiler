# Research: sources/llvm-project/libc/test/src/stdlib/strtoull_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/strtoull_test.cpp` instantiates the shared `StrtolTest` integer-conversion suite for LLVM libc's `strtoull` routine. It checks parsing, base handling, end-pointer placement, and range signaling for `unsigned long long` results.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::strtoull(const char *, char **, int)`. The file expands `STRTOL_TEST(strtoull, LIBC_NAMESPACE::strtoull)`, deriving the return type from the function signature.

## Control Flow
Local control flow is just macro expansion. The generated fixture runs invalid-base, clean and messy base-10 parsing, exhaustive short strings in bases 2 through 36, hexadecimal prefix behavior, and automatic base selection.

## Dependencies
Dependencies are `src/stdlib/strtoull.h`, `StrtolTest.h`, and the unit-test framework. CMake adds `.strtol_test_support` and `libc.src.stdlib.strtoull`.

## Integration Points
This file binds the common `strto*` integer test harness to the concrete exported `strtoull` implementation in `libc-stdlib-tests`.

## Risks
The helper is broad but still synthetic: locale, extremely long mixed strings beyond the helper cases, and implementation-specific errno preservation are outside the local wrapper. Failures can originate in shared conversion support rather than this thin file.

## Test/Build Signals
Build signal: the return type deduction and macro-generated tests compile. Test signal: values, `errno`, and `str_end` offsets match the shared expectations across bases and range boundaries.
