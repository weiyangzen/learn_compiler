# Research: sources/llvm-project/clang/test/CodeGen/transparent-union.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/transparent-union.c`
Purpose: checks transparent union call lowering, direct calls, indirect calls, and attribute placement before vs after the typedef name. Symbols `transp_t0`, `f0`, `f1_0`, and `f1_1` verify that callers pass the underlying pointer-shaped value; risk is parser attribute placement altering ABI.
