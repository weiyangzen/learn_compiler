# Research: sources/llvm-project/clang/test/SemaCXX/designated-initializers-base-class.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/designated-initializers-base-class.cpp`
Purpose: regression for designated initializer interaction with base-class aggregate elements in pre-C++20 extension mode. Symbols are `B`, `D : B`, and `D d = {1, .y = 2}`. Integration role: tiny check that Clang warns as C99 extension but still parses base-plus-designator initialization.
