# Research: sources/llvm-project/clang/test/Sema/attr-naked.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-naked.cpp`
Purpose: C++ naked-function coverage, focused on member functions and `this` references, plus `__declspec(naked)` behavior under MS compatibility. `Foo::bar` proves `this`-based references are banned, `bar2` shows static member access is allowed, and `Bar` exercises declspec subject rules; integration role is preventing C++-specific hidden state from leaking into naked codegen.
