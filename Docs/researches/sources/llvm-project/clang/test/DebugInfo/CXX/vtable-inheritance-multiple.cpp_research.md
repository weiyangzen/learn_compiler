# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-multiple.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-multiple.cpp`
Same `__clang_vtable`/vtable emission pattern as above, but for plain multiple inheritance without virtual bases (`CBaseOne`, `CBaseTwo`, `CDerived`). It isolates the non-virtual multiple-inheritance case so layout complexity does not mask debug-member ownership issues.
