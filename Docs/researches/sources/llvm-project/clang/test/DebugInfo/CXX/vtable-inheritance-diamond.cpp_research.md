# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-diamond.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-diamond.cpp`
Checks vtable globals and synthetic `__clang_vtable` static members for a diamond-like multiple inheritance shape (`CBase`, `CLeft`, `CRight`, `CDerived`). This integrates class hierarchy layout with per-type debug globals, and the main study point is that every participating class gets its own `__clang_vtable` metadata member.
