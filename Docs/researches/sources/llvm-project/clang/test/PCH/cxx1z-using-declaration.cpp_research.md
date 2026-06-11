# Research: sources/llvm-project/clang/test/PCH/cxx1z-using-declaration.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx1z-using-declaration.cpp`
Purpose: tests pack-expanded using-declarations through PCH. Important symbols are template `A : T... { using T::f ...; }`, structs `X/Y/Z`, inline `a`, and `test()` calling `a.g()` with varying arities. Dependencies/integration: C++17 pack expansion in using-decls and overload resolution after import. Risk/study note: failure on three args confirms the generated overload set is exact.
