# Research: sources/llvm-project/clang/test/CodeCompletion/crash-func-init.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/crash-func-init.cpp`
Another recovery regression, this time inside a broken function-pointer return type (`flo`). Completion should still offer `float`, proving the parser keeps enough declarator context alive.
