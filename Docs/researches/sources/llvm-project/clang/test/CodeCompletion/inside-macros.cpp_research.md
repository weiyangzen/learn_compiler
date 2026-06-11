# Research: sources/llvm-project/clang/test/CodeCompletion/inside-macros.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/inside-macros.cpp`
Regression for code completion positions inside a macro-expanded token (`ID(input_var)`). Completion at start/middle/end of `input_var` should still find the original local variable, showing macro source mapping is preserved.
