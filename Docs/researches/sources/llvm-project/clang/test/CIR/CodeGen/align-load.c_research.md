# Research: sources/llvm-project/clang/test/CIR/CodeGen/align-load.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/align-load.c`
Purpose: alignment propagation test for loads from structs, unions, and reduced-alignment typedefs. Symbols/config: `struct S`, `union U`, typedef `myint __attribute__((aligned(1)))`, function `loadAligned`. Deps/integration: CIR/LLVM load alignment calculation. Risks/study notes: demonstrates alignment comes from both field offset and enclosing object alignment, with unions forcing maximal common alignment.
