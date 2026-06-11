# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ms-novtable.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-novtable.cpp`
Verifies `__declspec(novtable)` does not suppress debug representation of the vptr or synthetic `__clang_vtable`-like class structure details in CodeView-style metadata for `Foo`. Important symbols are `_vptr$Foo`, `__vtbl_ptr_type`, and virtual `dummy`; risk is conflating codegen `novtable` behavior with debug-type elision.
