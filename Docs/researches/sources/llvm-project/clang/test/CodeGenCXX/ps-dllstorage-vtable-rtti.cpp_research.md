# Research: sources/llvm-project/clang/test/CodeGenCXX/ps-dllstorage-vtable-rtti.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ps-dllstorage-vtable-rtti.cpp`
Platform-sensitive test for propagating `dllexport`/`dllimport` from classes or non-inline members to Itanium vtable and RTTI symbols on Windows/PS targets. Key cases are `FullImport/Export`, `PartImport/Export`, and `ConsExport`; this is important for cross-TU ABI linkage correctness.
