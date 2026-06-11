# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-array.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-array.cpp`
Smoke test for a former crash when emitting debug info for array-valued template arguments inside `unique_ptr<Vertex<2>[]>`. There are no `FileCheck` assertions; its role is purely “does not assert” coverage for template-array type handling.
