# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-virtual.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-virtual.cpp`
Virtual-inheritance counterpart to the simple and multiple-inheritance tests, validating vtable globals and `__clang_vtable` synthetic members for `CBase`, `CLeft`, `CRight`, and `CDerived`. The risk area is that virtual inheritance adds more complex vtable layout but should not change debug-member ownership semantics.
