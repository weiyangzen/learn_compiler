# Research: sources/llvm-project/libc/test/src/stdlib/mbstowcs_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/mbstowcs_test.cpp` validates conversion of UTF-8 multibyte strings to wide-character arrays through `mbstowcs`.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::mbstowcs(wchar_t *, const char *, size_t) -> size_t`. The tests use `wchar_t` buffers, pointer identity checks for source nonmutation, and `ErrnoCheckingTest` for invalid sequences.

## Control Flow
Control flow covers ASCII, single four-byte characters, multiple multibyte characters, mixed byte lengths, destination limits, invalid first and middle bytes, null destination counting, errno behavior after partial reads, and a null-pointer death test when null checks are enabled.

## Dependencies
Dependencies are `errno_macros`, `wchar_t` type proxy, `null_check` macros, `src/stdlib/mbstowcs.h`, `ErrnoCheckingTest`, and `Test.h`. CMake links the libc implementation and errno/unit-test support.

## Integration Points
It integrates whole-string multibyte decoding with both result-buffer writes and count-only operation when the destination is null.

## Risks
Risks include no locale-state handling and assumptions that the implementation treats input as UTF-8. Destination termination behavior is sampled but not exhaustively tested across every boundary length.

## Test/Build Signals
Build signal: target compiles with `wchar_t` and optional null-check death testing. Test signal: decoded code points, returned counts, destination preservation past limits, source pointer stability, and `EILSEQ` all match expectations.
