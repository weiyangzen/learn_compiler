# Research: sources/llvm-project/libc/test/src/stdlib/mbtowc_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/mbtowc_test.cpp` tests conversion of a single UTF-8 multibyte character to `wchar_t` through `mbtowc`.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::mbtowc(wchar_t *, const char *, size_t) -> int`. Tests use explicit byte arrays for two-, three-, and four-byte sequences and an errno-checking fixture for invalid forms.

## Control Flow
Control flow covers ASCII, valid multibyte sequences, insufficient lengths, invalid leading and trailing bytes, valid sequences with extra following bytes, two consecutive two-byte characters, null source handling, and null destination handling.

## Dependencies
Dependencies are `errno_macros`, `wchar_t` type proxy, `src/stdlib/mbtowc.h`, `ErrnoCheckingTest`, and `Test.h`. CMake links `libc.src.stdlib.mbtowc`.

## Integration Points
It integrates the single-character conversion path used by wider multibyte APIs and validates both output storage and read-byte counts.

## Risks
Risks include UTF-8-specific expectations and no stateful locale coverage. Some invalid or short cases differ in errno behavior, so tests must track exact API semantics.

## Test/Build Signals
Build signal: target compiles with wide-character type support. Test signal: decoded values, byte counts, null behavior, and `EILSEQ` on invalid sequences are correct.
