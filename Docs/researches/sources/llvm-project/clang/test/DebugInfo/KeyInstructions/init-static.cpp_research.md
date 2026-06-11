# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-static.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-static.cpp`
Purpose: verifies static reference initialization (`static int &b = *a`) groups the load of `a` and store to the backing global into one source atom. Dependencies are C++ static local lowering and LLVM debug metadata on the synthetic global `[[b_addr]]`. Risk/study: useful for studying how static local initialization statements are represented when no user-visible variable store exists on the stack.
