# Research: sources/llvm-project/clang/test/CodeGen/fake-use-lambda.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-lambda.cpp`
Purpose: regression that fake-use emission works inside orphan and nested lambdas without crashes. Symbols are `S::a`’s lambda and `func`’s lambda; integration role is C++ lambda frame/live-range handling.
