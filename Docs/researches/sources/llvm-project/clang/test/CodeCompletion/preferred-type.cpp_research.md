# Research: sources/llvm-project/clang/test/CodeCompletion/preferred-type.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/preferred-type.cpp`
Tiny preferred-type regression for boolean conditions in `if`, `while`, and `for`. Completion at those positions should report preferred type `_Bool`, documenting expected-type propagation into conditional expressions.
