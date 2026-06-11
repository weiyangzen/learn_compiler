# Research: sources/llvm-project/clang/test/Lexer/conflict-marker.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/conflict-marker.c`
Purpose: recovery test for version-control conflict markers in source. Important symbols/config: includes diff3, normal, and Perforce marker styles, then uses resulting declarations in later code to test parser recovery; also ends with `<<<<<<<>>>>>>>` malformed token stream. Dependencies/integration: lexer must diagnose markers as special syntax and still produce enough tokens for continued parsing. Risks/study notes: this is recovery-oriented, not strict semantic correctness.
