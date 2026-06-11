# Research: sources/llvm-project/clang/test/Lexer/eof-string.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/eof-string.c`
Purpose: EOF recovery for unterminated string literal. Important symbols/config: final line `char c = "\` expects missing-terminator warning and parser errors. Dependencies/integration: same end-buffer path as `eof-char.c` but for strings. Risks/study notes: another no-trailing-newline regression file.
