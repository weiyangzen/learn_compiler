# Research: sources/llvm-project/clang/test/Analysis/overloaded-delete-in-system-header.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/overloaded-delete-in-system-header.cpp`
Purpose: verifies analyzer handling of `delete` when the relevant overloaded delete lives in a header included as either `-isystem` or normal include. Important dependency is `overloaded-delete-in-header.h`; integration role is ensuring system-header status does not break deallocation modeling.
