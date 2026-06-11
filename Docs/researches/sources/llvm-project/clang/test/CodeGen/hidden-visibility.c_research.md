# Research: sources/llvm-project/clang/test/CodeGen/hidden-visibility.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hidden-visibility.c`
Purpose: simple visibility test ensuring `__visibility__("hidden")` on a global produces hidden IR linkage metadata. The only symbol is `X`. Dependencies are attribute parsing and global visibility emission. Integration role is minimal but ABI-facing.
