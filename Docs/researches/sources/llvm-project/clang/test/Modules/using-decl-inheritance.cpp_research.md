# Research: sources/llvm-project/clang/test/Modules/using-decl-inheritance.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/using-decl-inheritance.cpp`
- Purpose: checks that a `using` declaration importing a base-class member remains valid across module boundaries.
- Important symbols/configuration: module `A` defines `struct A { virtual void Foo(double) const; }`; module `B` imports `A`, derives `struct B : A`, adds `using A::Foo`, and redeclares `Foo`; `main` calls `b.Foo(1.0)`.
- Dependencies/integration: runs with and without `-fmodules-local-submodule-visibility`, using inline module definitions.
- Risks/study notes: small positive test covering inheritance lookup plus deserialized using-decls.
