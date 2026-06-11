# Research: sources/llvm-project/clang/test/Parser/asm-qualifiers.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/asm-qualifiers.c`
Purpose: validates qualifier parsing for GNU `asm`: `volatile`, `inline`, and `goto`, including all permutations, duplicates, underscore-spelled forms, and rejection of meaningless global uses. The file is entirely about grammar and diagnostics, not codegen. Integration role is robust asm qualifier parsing.
