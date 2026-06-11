# Research: sources/llvm-project/clang/test/Sema/captured-statements.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/captured-statements.c`
Purpose: semantic rules for `#pragma clang __debug captured` regions. It tests label visibility across capture boundaries, invalid `break`/`continue`/`return`, lexical access through nested captures, and interactions with blocks and `__block` variables. Integration role: frontend support for Clang’s captured-statement extension. Study note: the block/captured-statement interaction rules are the most specialized part, especially the prohibition on capturing `__block` variables into captured statements.
