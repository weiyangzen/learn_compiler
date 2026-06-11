# Research: sources/llvm-project/clang/test/Parser/cxx-undeclared-identifier.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-undeclared-identifier.cpp`
- Purpose: recovery around implicit-int-like undeclared identifiers and invalid qualified names.
- Key items: namespace `ImplicitInt`, `S::f() {}`, `int f(a::b::c);`, `class Foo::Bar`.
- Role / risks / notes: validates that parser still forms declarations well enough to emit undeclared-identifier diagnostics.
