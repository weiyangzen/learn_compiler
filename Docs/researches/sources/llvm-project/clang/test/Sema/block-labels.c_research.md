# Research: sources/llvm-project/clang/test/Sema/block-labels.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/block-labels.c`
Purpose: checks label scoping with nested blocks. Functions `a`, `b`, `d`, and `c` show that labels inside blocks are distinct scopes and that outer gotos cannot target block-local labels. Integration role: guards control-flow scope rules during block semantic analysis.
