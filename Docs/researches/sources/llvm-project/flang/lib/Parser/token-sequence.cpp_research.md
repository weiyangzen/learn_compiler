# Research: sources/llvm-project/flang/lib/Parser/token-sequence.cpp

## Purpose

`token-sequence.cpp` implements `TokenSequence`, the prescanner/preprocessor token container. It stores token start offsets, character bytes, and offset-to-provenance mappings, and provides operations for copying, appending, lowercasing, blank/comment removal, emission to cooked source, diagnostics, and debugging.

## Important APIs and Data Structures

- Storage operations include move assignment, `clear()`, `pop_back()`, `swap()`, `shrink_to_fit()`, `Put()`, `CopyAll()`, `CopyWithProvenance()`, and `AppendRange()`.
- Token navigation includes `SkipBlanks()`, `SkipBlanksBackwards()`, and `IsAnythingLeft()`.
- Normalization includes `ToLowerCase()`, `RemoveBlanks()`, `RemoveRedundantBlanks()`, and `ClipComment()`.
- Emission and diagnostics include `Emit(CookedSource&)`, `CheckBadFortranCharacters()`, `BadlyNestedParentheses()`, and `CheckBadParentheses()`.
- Provenance queries include `GetCharProvenance()`, `GetTokenProvenance()`, `GetTokenProvenanceRange()`, `GetIntervalProvenanceRange()`, and `GetProvenanceRange()`.

## Control Flow

The prescanner appends token characters with provenance and closes tokens as lexical units are completed. Macro and continuation handling may copy or append ranges between token sequences while preserving provenance. Before emission, tokens may be lowercased, blank-compressed, comment-clipped, or checked for invalid characters and parentheses. `Emit()` writes character bytes and provenance mappings into `CookedSource`.

## Dependencies

The implementation depends on `token-sequence.h`, `prescan.h` for directive sentinel checks, character utilities, messages, provenance mappings, `CookedSource`, and LLVM raw streams.

## Integration Points

`Prescanner` uses `TokenSequence` as its primary statement buffer. `Preprocessor` consumes and produces token sequences for directives and macro replacement. `CookedSource` receives emitted text and mappings. Diagnostics use token provenance ranges to report bad characters and unmatched parentheses.

## Risks

Copying and appending must keep `start_`, `nextStart_`, `char_`, and `provenances_` synchronized. `ToLowerCase()` deliberately avoids changing character literal content while lowercasing identifiers, exponents, and BOZ prefixes; mistakes can change program semantics. Comment clipping must preserve compiler directive sentinels while removing ordinary comments.

## Test and Build Signals

Signals include macro replacement preserving source locations, correct lowercasing of identifiers and numeric exponents without corrupting literals, blank removal in fixed/free form, directive comments retained, invalid character diagnostics, unmatched parenthesis diagnostics, and successful cooked-source provenance queries after emission.
