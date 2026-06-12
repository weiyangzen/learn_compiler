# Research: sources/llvm-project/flang/include/flang/Parser/characters.h

## Purpose
`characters.h` declares character classification, case conversion, escaping, encoding, decoding, and literal-quoting utilities used by the Fortran parser.

## Important APIs/data structures
Important APIs include predicates for letters, digits, identifier characters, printability, whitespace, and valid token characters; case conversion helpers; digit value helpers; `BackslashEscapeValue` and `BackslashEscapeChar`; `EncodedCharacter` and `DecodedCharacter`; `EncodeCharacter`, `EncodeString`, `EmitQuotedChar`, `QuoteCharacterLiteral`, `UTF_8CharacterBytes`, `DecodeRawCharacter`, `DecodeCharacter`, and `DecodeString`. Important data includes `useHexadecimalEscapeSequences` and `Encoding { LATIN_1, UTF_8 }`.

## Control flow
Inline predicates classify ASCII-range characters without `<cctype>`. Encoding and decoding are specialized by `Encoding`. `EmitQuotedChar` emits printable bytes directly, uses named escapes where supported, and falls back to hex or octal escape sequences for nonprintable bytes depending on `useHexadecimalEscapeSequences`.

## Dependencies
It depends on standard optional, string, size, and integer utilities.

## Integration points
Lexing, parsing, diagnostics, and source literal handling use these utilities to normalize identifiers, validate token characters, and quote/decode character literals across Latin-1 and UTF-8 inputs.

## Risks
The helpers intentionally model Fortran tokenization rather than locale-dependent C classification. Global `useHexadecimalEscapeSequences` affects quoting behavior. Escape support omits `\a` for PGF90 compatibility, which callers must not assume is accepted.

## Test/build signals
Tests should cover ASCII classification, identifier legality, Fortran 2023 `?` token support, OpenMP selector braces, escape encode/decode, Latin-1 and UTF-8 round-trips, invalid UTF-8, quoting with hex and octal modes, and newline escaping.
