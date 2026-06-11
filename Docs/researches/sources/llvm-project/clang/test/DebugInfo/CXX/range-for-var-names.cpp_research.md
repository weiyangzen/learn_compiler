# Research: sources/llvm-project/clang/test/DebugInfo/CXX/range-for-var-names.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/range-for-var-names.cpp`
Verifies generated range-for helper variable names are uniquified (`__range1`, `__begin1`, `__end1`, etc.) across nested loops. This is a debugger usability test for desugared locals; without it, nested range-fors would alias synthetic variable names.
