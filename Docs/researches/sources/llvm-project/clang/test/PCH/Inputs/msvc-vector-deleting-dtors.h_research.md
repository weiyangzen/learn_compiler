# Research: sources/llvm-project/clang/test/PCH/Inputs/msvc-vector-deleting-dtors.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/msvc-vector-deleting-dtors.h`
Purpose: MSVC ABI fixture for vector deleting destructor behavior. Important symbols are `Base1::operator delete[]`, `Base2::operator delete`, `Derived` with virtual dtor, and `in_h_tests` calling both global and unqualified `delete[]`. Dependencies/integration: delete expression lowering under MS ABI. Risk/study note: unqualified `delete[] p1` should consider class-specific delete[], unlike `::delete[] p`.
