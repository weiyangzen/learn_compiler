# Research: sources/llvm-project/clang/test/CIR/CodeGen/align-store.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/align-store.c`
Purpose: alignment propagation test for stores, including packed-like typedef alignment and varied field offsets. Symbols/config: `myint`, `StructA`, `StructB`, functions `test1`..`test3`. Deps/integration: CIR/LLVM store alignment computation. Risks/study notes: useful counterpart to `align-load.c`; `StructB` shows same-type fields can legitimately get different alignments based on offset.
