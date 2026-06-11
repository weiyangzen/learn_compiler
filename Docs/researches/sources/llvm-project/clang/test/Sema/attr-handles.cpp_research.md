# Research: sources/llvm-project/clang/test/Sema/attr-handles.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-handles.cpp`
Purpose: tests Fuchsia-style handle lifetime annotations. Important symbols are parameter annotations `acquire_handle`, `use_handle`, `release_handle`, lambda/function pointer forms, wrong-subject warnings, argument parsing failures, and typedef `callback`. Integration role: validates that these attributes attach only where handle-flow analysis expects them, especially output parameters and function/typedef contexts. Study note: `g(int a acquire_handle(...))` is a useful distinction between syntactically parameter-attached and semantically output-only.
