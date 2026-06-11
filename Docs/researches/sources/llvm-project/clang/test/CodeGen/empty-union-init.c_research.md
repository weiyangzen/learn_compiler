# Research: sources/llvm-project/clang/test/CodeGen/empty-union-init.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/empty-union-init.c`
Purpose: smoke test for initializing a struct containing an empty union. `columnMem` references static `nullMem = { {} }`; risk is crashing or mis-lowering empty aggregate initializers.
