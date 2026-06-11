# Research: sources/llvm-project/clang/test/SemaCXX/crash-GH67914.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-GH67914.cpp`
Purpose: complex template-instantiation crash reproducer involving dependent aliases, masks, arrays, and static member calls. Important symbols are `Mask`, `Array`, `StaticArrayImpl`, `conditional_t`, and `load`; expected diagnostics are loose because the goal is stability under heavy dependent instantiation. Integration role is crash resistance in template sema.
