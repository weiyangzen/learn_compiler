# Research: sources/llvm-project/clang/test/CodeGenCXX/pfp-load-store.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-load-store.cpp`
Purpose: sanity test that ordinary field and nested-field accesses on protected structs trigger PFP instrumentation. Important symbols: `Pointer`, `ArrayType`, `Array`, `Struct`, `test_pointer`, `test_struct`. Dependencies/integration: experimental tagged PFP on AArch64. Risks/study notes: narrow test, but it proves instrumentation survives nested aggregate traversal.
