# Research: sources/llvm-project/clang/lib/Format/IntegerLiteralSeparatorFixer.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/IntegerLiteralSeparatorFixer.cpp`
Purpose: rewrites integer literal digit separators according to `FormatStyle.IntegerLiteralSeparator`.

Important symbols/configuration:
- `Base` enum and `getBase()` classify binary/decimal/hex vs other.
- `process()`: selects separator char by language (`'` for C/C++/ObjC with language support, `_` for C#/Java/JS), computes per-base insertion/removal thresholds, lexes raw tokens, and emits `tooling::Replacement`s.
- `CalcMinAndMax` normalizes style thresholds.
- `checkSeparator()` validates current grouping from right to left.
- `format()` either strips separators or reinserts them in configured group sizes.

Dependencies:
- `TokenAnalyzer` ecosystem via header.
- clang raw lexer and `AffectedRangeManager`.
- `FormatStyle` numeric separator settings.

Integration role:
- Post-lex formatting fixer pass, separate from whitespace formatting.
- Honors `clang-format off/on` comments and affected ranges.

Risks:
- Manual trimming of prefixes/suffixes/exponents is language-heuristic and may miss novel literal forms.
- Explicitly skips “other” bases and floating-like literals.
- C++ suffix handling uses hardcoded suffix character sets and may need updates with language evolution.

Study notes:
- This pass operates on raw tokens, not `FormatToken`s.
- Good example of a style-driven textual fixer that intentionally avoids semantic parsing.
