# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-member.cpp`
Purpose: validates default member initializers in a class produce separate key-instruction atoms for member stores. Symbols are class `Cls`, struct `B`, and the checked `store i32 1` / `store float 5.0`; integration is simple object construction in `fun()`. Risk/study: a compact smoke test for constructor-emitted member init sequencing.
