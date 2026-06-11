# Research: sources/llvm-project/clang/test/SemaCXX/crash-GH121274.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-GH121274.cpp`
Purpose: regression that `__PRETTY_FUNCTION__` in a lambda trailing-return `decltype` does not crash semantic analysis. The optional `__FUNCSIG__` branch covers the Microsoft spelling. Integration role is builtin string handling in lambda declarator contexts.
