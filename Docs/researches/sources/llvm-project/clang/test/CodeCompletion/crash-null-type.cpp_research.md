# Research: sources/llvm-project/clang/test/CodeCompletion/crash-null-type.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/crash-null-type.cpp`
Regression for structured-binding completion when the range expression is unresolved. Even though `y` is unknown, completion on `loopVa` should still offer `loopVar`, showing null/incomplete type information does not prevent local binding suggestions.
