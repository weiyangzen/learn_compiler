# Research: sources/llvm-project/clang/test/SemaCXX/overloaded-builtin-operators-cxx17.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overloaded-builtin-operators-cxx17.cpp`
Checks the C++17 removal of builtin increment for `bool`, even through a user-defined conversion to `bool&`. `BoolRef br++;` must error. Integration is version-gated builtin operator availability.
