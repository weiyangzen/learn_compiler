# Research: sources/llvm-project/clang/test/Analysis/placement-new-user-defined.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/placement-new-user-defined.cpp`
Purpose: no-diagnostics test for a user-defined placement `operator new(std::size_t, void*)` that simply forwards to the standard one. Important symbols are class `X`, its placement allocator, and a too-small `short buf`; integration role is that the `cplusplus.PlacementNew` checker should not overreach into user-defined forwarding forms in this scenario.
