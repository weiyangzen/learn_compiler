# Research: sources/llvm-project/clang/test/Lexer/c2x_digit_separators.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/c2x_digit_separators.c`
Purpose: C2x lexer test for apostrophe digit separators in integers, floats, `#line`, UCNs, and extended characters. Important symbols/config: valid `_Static_assert`s plus many malformed placements (`0x'ff`, `1'e1`, `0x0'p+1`, etc.) with precise diagnostics. Dependencies/integration: pure lexical grammar validation under `-std=c2x`. Risks/study notes: separator rules differ before/after radix markers, exponents, and escapes; the UCN/UTF-8 cases ensure separators do not merge with identifier-like suffixes.
