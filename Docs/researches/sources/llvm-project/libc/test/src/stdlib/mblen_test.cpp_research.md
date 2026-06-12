# Research: sources/llvm-project/libc/test/src/stdlib/mblen_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/mblen_test.cpp` tests UTF-8 multibyte length decoding through LLVM libc's `mblen`.

## Important APIs/Data Structures
The key API is `LIBC_NAMESPACE::mblen(const char *, size_t) -> int`. The fixture derives from `ErrnoCheckingTest` to distinguish incomplete sequences from invalid byte sequences using `EILSEQ`.

## Control Flow
Tests cover one-, two-, three-, and four-byte sequences, insufficient input lengths, invalid leading bytes, invalid multi-byte arrangements, null string input, and the null terminator returning zero length.

## Dependencies
Dependencies are `hdr/errno_macros.h`, `src/stdlib/mblen.h`, `ErrnoCheckingTest`, and `Test.h`. CMake links `libc.src.stdlib.mblen` and errno macro support.

## Integration Points
It integrates the locale-independent multibyte decoding path into the `stdlib` test suite and parallels `mbtowc_test.cpp` without storing a decoded wide character.

## Risks
Risks include assumptions about UTF-8 behavior and no stateful locale coverage. Some insufficient-read cases intentionally do not set `errno`, so errno expectations are subtle.

## Test/Build Signals
Build signal: the errno-checking target compiles. Test signal: valid sequence lengths, null handling, and `EILSEQ` on invalid starts match expectations.
