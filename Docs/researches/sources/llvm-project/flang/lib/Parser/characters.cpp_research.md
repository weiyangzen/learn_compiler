# Research: sources/llvm-project/flang/lib/Parser/characters.cpp

## Purpose
This file implements character encoding, decoding, escaping, and quoting utilities used by the parser for Fortran character literals and source text handling.

## Important APIs/data structures
- Global `useHexadecimalEscapeSequences` controls escape behavior outside this file.
- `UTF_8CharacterBytes(const char *)` predicts byte count from a leading UTF-8 byte.
- `QuoteCharacterLiteral()` overloads quote `std::string`, `std::u16string`, and `std::u32string`.
- `EncodeCharacter<Encoding::LATIN_1/UTF_8>()` and `EncodeCharacter(Encoding, char32_t)` create `EncodedCharacter` values.
- `EncodeString<Encoding, STRING>()` converts strings into parser byte strings.
- `DecodeRawCharacter<Encoding>()`, `DecodeCharacter<Encoding>()`, and `DecodeCharacter(Encoding, ...)` decode source bytes into `DecodedCharacter`.
- `DecodeString<RESULT, Encoding>()` decodes complete strings, optionally interpreting backslash escapes.

## Control flow
Encoding paths branch on target encoding and Unicode scalar size, filling `EncodedCharacter::buffer` and `bytes`. Decoding first handles LATIN-1 directly or validates minimal UTF-8 sequences for UTF-8. When backslash escapes are enabled, `DecodeCharacter` recognizes `\u` hexadecimal forms for UTF-8 and otherwise routes through escape decoding, including standard escapes, octal, two-digit hexadecimal, and PGI-compatible unknown-letter escapes. String decoding repeatedly consumes the decoded byte count, falling back to raw bytes on invalid input.

## Dependencies
- Depends on `flang/Parser/characters.h` for encoding types and declarations.
- Uses character classification helpers such as `IsOctalDigit`, `IsHexadecimalDigit`, `BackslashEscapeValue`, and `ToLowerCaseLetter`.
- Uses `flang/Common/idioms.h` for `CHECK`.

## Integration points
- Character literal token parsers rely on these routines for interpreting cooked literal text.
- `QuoteCharacterLiteral` supports diagnostics and parse-tree rendering that need valid Fortran-style character literal output.
- FORMAT and Hollerith parsing in `io-parsers.cpp` share character literal primitives defined around these utilities.

## Risks
- UTF-8 validation must reject non-minimal encodings and incomplete byte sequences; relaxing it could accept invalid source text.
- Escape behavior is compatibility-sensitive, especially unknown-letter escapes and optional hexadecimal forms.
- LATIN-1 encoding asserts code points fit in one byte.
- The UTF-8 encoder supports up to six bytes even though Unicode scalar values are smaller, so downstream assumptions must be clear.

## Test/build signals
- Tests should cover LATIN-1 and UTF-8 encode/decode, valid and invalid multibyte sequences, backslash escapes, octal/hex escapes, `\u` forms, and quote doubling.
- Character literal parser tests are the main integration signal.
- Debug builds may catch invalid LATIN-1 code points through `CHECK`.
