# Research: sources/llvm-project/clang/test/SemaCXX/crash-GH76228.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-GH76228.cpp`
Purpose: regression for C++20 parenthesized initialization when members or bases are incomplete. `foo`, `bar`, arrays of `incomplete`, and derived aggregates all force incomplete-type diagnostics without crashing. Integration role is paren-init plus incomplete-type checking.
