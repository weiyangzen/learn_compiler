# Research: sources/llvm-project/clang/test/PCH/cxx-mangling.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-mangling.cpp`
Purpose: checks mangling stability for unnamed struct types inside another struct after PCH import. Important symbols are `struct A { struct {int a;} a; struct {int b;} b; }`, template `f(T)`, and `g(A)` calling `f(a.b)` then `f(a.a)` with distinct mangled names. Dependencies/integration: Itanium mangling for unnamed members and PCH type identity. Risk/study note: anonymous subobject mangling is easy to regress if type numbering changes.
