# Research: sources/llvm-project/clang/lib/Format/NumericLiteralInfo.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/NumericLiteralInfo.cpp`
Purpose: computes structural positions inside a numeric literal string for reuse by fixers.

Important symbols/configuration:
- `NumericLiteralInfo::NumericLiteralInfo(StringRef Text, char Separator)` populates:
  - `BaseLetterPos`
  - `DotPos`
  - `ExponentLetterPos`
  - `SuffixPos`
- Handles binary/hex/JS octal prefixes, decimal/hex points, exponent letters (`e`/`p`), separators, and trims C++ UDL suffix scanning at `_`.

Dependencies:
- LLVM `StringExtras` / `StringRef`.

Integration role:
- Shared parser-lite utility for numeric literal transformations, especially `NumericLiteralCaseFixer`.

Risks:
- It is syntax-shape analysis only, not full language validation.
- Assumes enough regularity in token text; malformed literals may produce imperfect splits.

Study notes:
- Small but central helper; read before the numeric fixer implementations.
- `Separator` parameter is the key cross-language customization point.
