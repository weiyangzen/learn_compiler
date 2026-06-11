# Research: sources/llvm-project/clang/test/CodeCompletion/after-function-equals.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/after-function-equals.cpp`
Tests keyword completions after `=` in special member and ordinary function declarations. The main rule under test is where `default` and/or `delete` are valid across constructors, copy/move assignment, comparison operators, and free functions, with a C++20 note for `operator==`.
