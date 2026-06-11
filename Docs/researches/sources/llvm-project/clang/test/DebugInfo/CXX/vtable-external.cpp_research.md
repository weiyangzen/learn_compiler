# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-external.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-external.cpp`
Cross-target/optimization test for when vtables and synthetic `__clang_vtable` members are emitted for classes with inline functions, non-inline functions, or only declarations, under visible vs hidden destructor definitions. It is highly binary-tooling relevant because it checks global symbol linkage (`external`, `available_externally`, COMDAT) and matching `DIGlobalVariable`/class-member metadata; the main risk is emitting debug vtable members when the backing vtable symbol is absent or vice versa.
