# Research: sources/llvm-project/clang/test/CodeGenCXX/zos-typename.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/zos-typename.cpp`
Purpose: verify ZOS typeinfo-name string encoding for class/struct names under different execution charset / bitness options. Important symbols are `TestClass`, `TestStruct`, globals `A`/`B`, and checks on `_ZTS*` string contents. Dependencies are RTTI name emission and z/OS charset handling. Study note: the file is about encoded type-name payloads, not ordinary C++ RTTI linkage.
