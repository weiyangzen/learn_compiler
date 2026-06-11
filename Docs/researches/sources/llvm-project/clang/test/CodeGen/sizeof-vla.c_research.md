# Research: sources/llvm-project/clang/test/CodeGen/sizeof-vla.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/sizeof-vla.c`
Purpose: ensures `sizeof` on a VLA becomes a runtime size computation. `f` creates `unsigned begin_set[n];` and passes `sizeof(begin_set)` to `g`, so the emitted IR must multiply by element size instead of treating it as a constant. Risk is VLA extent miscalculation or premature folding.
