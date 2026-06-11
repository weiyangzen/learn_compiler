# Research: sources/llvm-project/clang/test/Modules/Inputs/msvc-vector-deleting-dtors/msvc-vector-deleting-dtors.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/msvc-vector-deleting-dtors/msvc-vector-deleting-dtors.h`
Defines `Base1` with `delete[]`, `Base2` with `delete`, `Derived` with virtual dtor, and `in_h_tests` using global and class `delete[]`. Role is MSVC vector-deleting-dtor/operator-delete lookup fixture. Risk/study: deletion form resolution is the point.
