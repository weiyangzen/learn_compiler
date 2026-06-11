# Research: sources/llvm-project/clang/test/Analysis/CheckThatArraySubsciptNodeIsNotCollected.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/Analysis/CheckThatArraySubsciptNodeIsNotCollected.cpp`
Regression for analyzer exploded-graph node reclamation accidentally dropping array-subscript-origin notes. The loop with global `index` forces graph growth so the final null-dereference report must still retain origin notes from `array[index] = foo()`; this is infrastructure coverage for path-note preservation.
