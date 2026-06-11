# Research: sources/llvm-project/clang/test/SemaCXX/noescape-attr.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/noescape-attr.cpp`
Minimal attribute test: `noescape` may decorate pointer parameters but not arbitrary non-pointer parameters. `test1` leaves template dependence untouched, `test2` must warn. Integration is attribute target validation.
