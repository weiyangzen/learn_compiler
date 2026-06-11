# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-holder-self-reference.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-holder-self-reference.cpp`
Regression test for a former crash involving self-referencing `vtableHolder` on a local class `B : virtual V`. The expected self-reference is deliberate; the file’s role is stability of recursive metadata graphs.
