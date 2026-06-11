# Research: sources/llvm-project/clang/test/PCH/cxx-using.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-using.h`
Purpose: simple overload-set fixture with `struct B { void f(char); }; struct D : B { using B::f; void f(int); };`. Dependencies/integration: using-declaration import. Risk/study note: trivial but catches missed base-member import.
