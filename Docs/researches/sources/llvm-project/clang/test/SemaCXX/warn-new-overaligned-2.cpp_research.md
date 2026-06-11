# Research: sources/llvm-project/clang/test/SemaCXX/warn-new-overaligned-2.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-new-overaligned-2.cpp`
Purpose: ensures `-Wover-aligned` does not fire when the global `operator new` / `operator new[]` are user-declared, implying custom allocation may satisfy alignment. The over-aligned nested type is still present, so this is specifically a suppression/regression test for allocator override detection.
