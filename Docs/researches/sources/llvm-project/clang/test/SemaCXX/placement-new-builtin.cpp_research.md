# Research: sources/llvm-project/clang/test/SemaCXX/placement-new-builtin.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/placement-new-builtin.cpp`
Ensures builtin function identifiers like `__builtin_strchr` / `__builtin_strlen` are rejected as placement-new arguments unless directly called. Integration is builtin-function expression restrictions.
