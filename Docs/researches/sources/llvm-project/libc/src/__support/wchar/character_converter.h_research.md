# Research: sources/llvm-project/libc/src/__support/wchar/character_converter.h

## Purpose
Implements stateful conversion between UTF-8 bytes and UTF-32 code points using libc's internal `mbstate`.

## Important APIs/Data Structures
`CharacterConverter` wraps an `mbstate *` and exposes `clear`, `isFull`, `isEmpty`, `isValidState`, `push(char8_t)`, `push(char32_t)`, `pop_utf8`, `pop_utf32`, templated `pop`, and `sizeAs`.

## Control Flow
Pushing UTF-8 determines sequence length from leading one bits, stores payload bits, accepts continuation bytes, and reports `EILSEQ` on invalid byte patterns. Pushing UTF-32 computes the required UTF-8 length or rejects too-large code points. Popping UTF-32 requires a full sequence; popping UTF-8 emits the first or continuation byte and decrements stored-byte progress.

## Dependencies
Depends on errno macros, char types, bit utilities, type traits, common/error wrappers, math bit masks, and `mbstate`.

## Integration Points
Used by `mbrtowc`, `wcrtomb`, `StringConverter`, `mbsnrtowcs`, and `wcsnrtombs`.

## Risks
Validation focuses on sequence shape and maximum code point; overlong encodings and surrogate-range handling should be carefully tested. State reset behavior on errors affects restartable conversions.

## Test/Build Signals
Tests should cover 1- through 4-byte UTF-8, partial sequences, invalid leading and continuation bytes, too-large UTF-32 values, state reuse, and null character conversion.
