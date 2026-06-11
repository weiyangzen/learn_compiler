# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/type-info.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/type-info.cpp`
Purpose: validates RTTI and `typeid` behavior with relative vtables. Important symbols are `_ZTI*`, `_ZTS*`, RTTI proxies, `__cxa_bad_typeid`, and the negative vtable lookup via `llvm.load.relative.i32(..., -4)` to recover `type_info`. Integration role is ensuring the RTTI access path matches the relative layout; risk is bad negative offsets or proxy misuse breaking `typeid(*p)`.
