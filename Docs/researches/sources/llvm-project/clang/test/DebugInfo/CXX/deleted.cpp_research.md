# Research: sources/llvm-project/clang/test/DebugInfo/CXX/deleted.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/deleted.cpp`
Purpose: verifies deleted constructors, assignment operators, ref-qualified methods, and static methods are emitted with `DISPFlagDeleted`. Key symbol is class `deleted` and local `obj1` forcing some emission. Integration is C++11 deleted-function representation in debug metadata.
