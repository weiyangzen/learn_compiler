# Research: sources/llvm-project/clang/test/SemaCXX/default-argument-temporaries.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/default-argument-temporaries.cpp`
Purpose: verifies temporaries created for default constructor arguments are accepted without diagnostics. Symbols are minimal (`B`, `A(B b = B())`, `f()`), and the file is explicitly `expected-no-diagnostics`. Integration role: tiny sanity test for default-arg temporary materialization in constructors; risk is low but it catches over-eager lifetime/temporary diagnostics.
