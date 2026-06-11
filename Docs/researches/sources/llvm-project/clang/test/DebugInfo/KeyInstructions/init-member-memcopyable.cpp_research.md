# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member-memcopyable.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member-memcopyable.cpp`
Purpose: similar to the previous file, but for a single trivial member `h` copied as load/store rather than `memcpy`. Important checks assert the load is rank 2 and the store rank 1 within one atom group for both synthesized copy assignment and copy ctor. Risk/study: fragile against optimization or codegen changes that fold the copy or change the chosen copy primitive.
