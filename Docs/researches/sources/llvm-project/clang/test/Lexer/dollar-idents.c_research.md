# Research: sources/llvm-project/clang/test/Lexer/dollar-idents.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/dollar-idents.c`
Purpose: token-dump test for `$` in identifiers, with different behavior in assembler-with-cpp. Important symbols/config: source is just `$A`; C mode should dump identifier `'$A'`, assembler mode only `A`. Dependencies/integration: lexer mode differences for identifier syntax. Risks/study notes: shows assembly preprocess mode strips leading `$` semantics differently than C.
