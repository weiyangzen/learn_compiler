# Research: sources/llvm-project/clang/test/SemaCXX/auto-type-from-cxx.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/auto-type-from-cxx.cpp`
Purpose: reject GNU `__auto_type` in C++-only-invalid contexts such as conversion functions, function return types, trailing returns, lambda params, `decltype`, and `new`, while still permitting local deduction. Integration role is keeping the C extension out of C++ type syntax; the abstract-class template case is a regression add-on.
