# Research: sources/llvm-project/clang/lib/Format/NumericLiteralCaseFixer.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/NumericLiteralCaseFixer.cpp`
Purpose: standardizes case of numeric literal components (prefix, hex digits, exponent letter, suffix) per style.

Important symbols/configuration:
- `isNumericLiteralCaseFixerNeeded()` gates by supported languages and non-`Leave` style options.
- `transformComponent()` applies upper/lower/leave policy.
- `matchesReservedSuffix()` preserves C++ standard-library-reserved suffixes and UDL-like leading `_` suffixes.
- `format()` uses `NumericLiteralInfo` to split literal into components and selectively transform each.
- `process()` lexes raw tokens, honors affected ranges and format-off/on comments, and emits replacements.

Dependencies:
- `NumericLiteralInfo`.
- clang raw lexer and style settings.
- LLVM string helpers.

Integration role:
- Another raw-token textual fixer, independent of `FormatToken` semantic annotation.

Risks:
- Depends on `NumericLiteralInfo` segmentation accuracy.
- Reserved suffix list is hardcoded to current standard set; future suffixes require maintenance.
- Leaves UDL-like suffixes unchanged by design, so style normalization is partial.

Study notes:
- Unlike separator fixer, this pass transforms subcomponents rather than regrouping digits.
- Separator char passed to `NumericLiteralInfo` differs by language (`'` vs `_`).
