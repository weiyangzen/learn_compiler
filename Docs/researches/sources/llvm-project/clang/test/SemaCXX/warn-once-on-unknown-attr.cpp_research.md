# Research: sources/llvm-project/clang/test/SemaCXX/warn-once-on-unknown-attr.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-once-on-unknown-attr.cpp`
Purpose: checks that each unknown attribute site warns once, in both C++11 and C2x/C mode. It covers declaration, type-id, statement, and declaration-specifier positions; integration is parser attribute handling and duplicate-diagnostic suppression.
