# Research: sources/llvm-project/clang/test/Analysis/exploration_order/prefer_unexplored.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exploration_order/prefer_unexplored.cpp`
- Purpose: ensures unexplored-first strategies find loop-contained null dereferences with the expected note path.
- Important symbols: `coin`, `foo`, `foo2`, `bar`, `bar2`.
- Integration/risk notes: tests scheduler behavior rather than checker semantics; the exact chosen branches are part of the expected text output.
