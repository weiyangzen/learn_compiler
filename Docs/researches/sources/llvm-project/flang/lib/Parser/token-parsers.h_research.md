# Research: sources/llvm-project/flang/lib/Parser/token-parsers.h

## Purpose

`token-parsers.h` defines token-level parser primitives and small literal parsers used by Flang grammar productions. These parsers consume the prescanned cooked character stream, implement context-sensitive token matching, handle whitespace conventions, and parse basic literal fragments.

## Important APIs and Data Structures

- `AnyOfChars` and the `_ch` literal parse one character from a set.
- `TokenStringMatch` and `_tok`, `_sptok`, `_id` parse keyword/operator token strings with optional or mandatory space behavior.
- `space`, `spaceCheck`, and `MissingSpace()` implement whitespace handling and free-form missing-space diagnostics.
- Character and BOZ literal helpers include `CharLiteralChar`, `CharLiteral`, and `BOZLiteral`.
- Numeric helpers include `DigitString`, `DigitString64`, signed digit parsers, and space-ignoring variants for formats.
- Legacy and utility parsers include `HollerithLiteral`, `ConsumedAllInputParser`, `SkipPast`, `SkipTo`, `SkipPastNested`, `optionalBeforeColons`, `optionalListBeforeColons`, and `SkipStuffBeforeStatement`.
- Common tokens include `underscore`, `otherIdChar`, logical constants, `rawHollerithLiteral`, and `verbatim()`.

## Control Flow

Grammar productions invoke these constexpr parser objects through combinators. Token string parsers skip leading space, match case-insensitively against cooked characters, diagnose missing mandatory free-form spaces, enforce identifier completeness for `_id`, and skip trailing space as needed. Literal parsers consume structured token content and return parse-tree-ready values or `CharBlock`s.

`SkipStuffBeforeStatement` advances over blank lines, spaces, source-form compiler directives, and extension-permitted empty statements before statement parsing begins. Skip helpers support recovery by advancing to or past delimiters without building parse-tree nodes.

## Dependencies

The header depends on parser combinator infrastructure, type parser declarations, character sets and character classification utilities, provenance/source location types, language feature controls, and standard containers/optionals.

## Integration Points

All grammar files use these primitives for keywords, punctuation, literals, optional lists, recovery skipping, and source-form pre-statement cleanup. The prescanner's normalization choices directly affect how these token parsers see whitespace, case, comments, and literal text.

## Risks

Whitespace handling is context-sensitive and affects ambiguous Fortran syntax. `_tok`, `_sptok`, and `_id` have subtly different recognition semantics; incorrect use can accept invalid identifier prefixes or reject standard spellings. Literal parsers must align with prescanner behavior for quotes, BOZ extensions, Hollerith, and numeric overflow diagnostics.

## Test and Build Signals

Signals include keyword matching with and without spaces, mandatory-space warnings, identifier-completeness tests, character and BOZ literal parsing, numeric overflow diagnostics, FORMAT space-ignoring digit strings, Hollerith extension tests, and statement-leading source-form directive handling.
