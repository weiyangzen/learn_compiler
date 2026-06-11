# Research: sources/llvm-project/clang/test/SemaCXX/deduced-return-void.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deduced-return-void.cpp`
Purpose: isolates `auto`, `decltype(auto)`, `auto*`, and `auto&` deduction when bodies use bare `return`, `return void()`, or no return. Important symbols are mirrored function/lambda families in `JustAuto`, `DecltypeAuto`, `AutoPtr`, and `AutoRef`; dependencies are just `%clang_cc1 -verify` in C++14 and C++20. Integration role: ensures Clang distinguishes valid `void` deduction from invalid pointer/reference deduction and preserves lambda-specific wording; risk is accidental conflation of function and lambda diagnostics.
