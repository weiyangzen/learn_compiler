# Research: sources/llvm-project/libc/test/src/string/memmem_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/memmem_test.cpp` tests substring search over explicit byte ranges for LLVM libc's `memmem`.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::memmem(const void *, size_t, const void *, size_t)`. Tests use raw byte strings and `string_utils` helpers for comparisons.

## Control Flow
Control flow covers empty haystack/needle combinations, exact matches, first-match selection, exact-needle matching versus partial occurrences, embedded null bytes, absent needles, specified needle length shorter than the C string literal, and inadequate haystack length.

## Dependencies
Dependencies are config macros, `src/string/memmem.h`, `Test.h`, and `src/string/string_utils.h`. CMake links `libc.src.string.memmem`.

## Integration Points
It integrates raw byte substring search into `libc-string-tests`, separate from null-terminated `strstr` behavior.

## Risks
Risks include no randomized or very large haystack tests and no protected-page access checks. The test focuses on correctness of match start and explicit lengths.

## Test/Build Signals
Build signal: target links the `memmem` implementation. Test signal: returned pointers match the first valid byte-range match or null for misses.
