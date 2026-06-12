# Research: sources/llvm-project/libc/test/src/__support/wchar/utf8_to_32_test.cpp

## Purpose
Tests `CharacterConverter` when decoding UTF-8 byte sequences into UTF-32 code points.

## Important APIs/Data Structures
Uses `internal::mbstate`, `internal::CharacterConverter`, `push(char8_t)`, and `pop_utf32`. Error reporting uses `EILSEQ` for invalid byte sequences.

## Control Flow
Tests decode one-, two-, three-, and four-byte sequences. Invalid tests cover bad leading bytes, invalid continuation bytes, extra reads after a completed sequence, two valid sequences back-to-back, and popping before enough bytes have arrived.

## Dependencies
Includes errno macros, `error_or.h`, `character_converter.h`, `mbstate.h`, and the unit-test framework.

## Integration Points
This decoder feeds `StringConverter` and multibyte-to-wide libc routines.

## Risks
UTF-8 state machines are vulnerable to accepting invalid starts/continuations, failing to reset after errors, and permitting premature output.

## Test/Build Signals
Passing signal is exact decoded scalar values and expected `EILSEQ` or empty-result behavior on malformed or incomplete input.
