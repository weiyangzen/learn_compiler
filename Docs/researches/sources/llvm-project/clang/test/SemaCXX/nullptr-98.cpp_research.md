# Research: sources/llvm-project/clang/test/SemaCXX/nullptr-98.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nullptr-98.cpp`
Regression that Clang’s pre-C++11 extension `__nullptr` remains usable in C++98 and converts to `void*` cleanly. Purpose is compatibility. Low semantic risk.
