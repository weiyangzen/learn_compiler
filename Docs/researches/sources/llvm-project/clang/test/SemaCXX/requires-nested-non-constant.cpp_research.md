# Research: sources/llvm-project/clang/test/SemaCXX/requires-nested-non-constant.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/requires-nested-non-constant.cpp`
Targeted C++23 concepts test for a nested requirement that depends on a non-constant function parameter. The lambda in `A<C>::f` forms `requires (int x) { requires (x > 0) && (x < 10); }`, and the expected diagnostics trace substitution into a non-constant expression. Integration role is constraint satisfaction and diagnostic note chaining; study note is that it isolates the “unknown value in nested requirement” path cleanly.
