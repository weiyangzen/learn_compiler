# Research: sources/llvm-project/clang/test/CodeCompletion/function-overloads.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/function-overloads.cpp`
Overload-list formatting test for nested function/constructor calls and ADL. It verifies active-argument indexing for overloaded `f`, constructor `A`, and ADL-found template `g`, while ensuring unrelated constructors are not suggested in ordinary call contexts.
