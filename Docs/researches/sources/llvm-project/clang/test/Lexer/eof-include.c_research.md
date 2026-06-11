# Research: sources/llvm-project/clang/test/Lexer/eof-include.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/eof-include.c`
Purpose: EOF recovery for unterminated angle include. Important symbols/config: final line `#include <\` expects `expected '>'` and matching-note diagnostics. Dependencies/integration: preprocessor directive parsing at end-of-buffer. Risks/study notes: verifies include lexing does not read past buffer on unfinished header names.
