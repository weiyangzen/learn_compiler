# Research: sources/llvm-project/clang/test/Sema/builtins-hvx-none.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-hvx-none.c`
Purpose: negative availability checks for Hexagon HVX vector builtins when no HVX feature is enabled. Important symbols are the explicit 128-byte/256-byte vector typedefs aliased to `HVX_Vector` and `HVX_VectorPair`, plus one builtin per HVX version tier (`hvxv60`, `hvxv62`, `hvxv65`). Dependencies/config: Hexagon target without HVX features, macro-selected subtests. Study note: unlike the scalar Hexagon files, these also validate that the frontend accepts the HVX vector typedef forms themselves.
