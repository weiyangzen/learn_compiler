# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/assignment-to-refptr.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/assignment-to-refptr.cpp`
WebKit checker no-warning test ensuring assignment into a `RefPtr` loop variable counts as safe ownership. `removeDetachedChildren` repeatedly assigns `child = child->nextSibling()`; the checker must recognize `RefPtr` as making the call argument safe.
