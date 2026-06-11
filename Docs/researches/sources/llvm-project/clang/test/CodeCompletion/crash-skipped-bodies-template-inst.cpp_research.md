# Research: sources/llvm-project/clang/test/CodeCompletion/crash-skipped-bodies-template-inst.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/crash-skipped-bodies-template-inst.cpp`
Ensures completion-triggered template instantiation still skips nested function bodies appropriately while keeping the enclosing body analyzed. The warning expectation on the outer `if (x = 10)` but not the inner one is the key mechanism check; completion then confirms `make_func<int>()` remains visible.
