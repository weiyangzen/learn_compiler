# Research: sources/llvm-project/clang/test/PCH/default-argument-with-immediate-calls.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/default-argument-with-immediate-calls.cpp`
Purpose: regression for C++20 immediate function calls appearing in default arguments and default member initializers across PCH. Important symbols are `consteval int immediate();`, `regular_function`, `S::a = immediate() + regular_function()`, and `f(int arg = immediate())`. Dependencies/integration: consteval call tracking, delayed definition of `immediate`, and use after import. Risk/study note: immediate-call validation timing is subtle.
