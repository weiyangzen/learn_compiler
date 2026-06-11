# Research: sources/llvm-project/clang/test/SemaCXX/no-warn-user-defined-literals-in-system-headers.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-warn-user-defined-literals-in-system-headers.cpp`
Ensures reserved user-defined literal suffix warnings are suppressed for declarations coming from a system header, but still emitted in user code. Dependency is the adjacent header included via `-isystem`. Integration is source-location classification and warning suppression logic.
