# Research: sources/llvm-project/clang/test/CodeGen/2003-06-22-UnionCrash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-06-22-UnionCrash.c`
Purpose: smoke test for a struct containing an anonymous union of arrays. Important symbol is `struct Blend_Map_Entry` with `float[5]` / `double[2]` union; compile-only guard against crash on layout.
