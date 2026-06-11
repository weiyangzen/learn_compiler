# Research: sources/llvm-project/clang/test/SemaTemplate/nested-template.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/nested-template.cpp`
General nested-template regression suite: nested classes, out-of-line definitions for member templates and nested classes, partial specializations, template-template parameters, invalid member variable templates, and several PRs. Symbols include `Outer<T>::Inner0/Inner1/ReallyInner`, overloaded `bar`, `X0<T*>::f`, `X2<T>::Inner`, `Foo::SomeField`, and `RefPack::A<k>().f(arr)`. Integration role is broad AST/Sema coverage for nested template declarations/definitions; risks are out-of-line matching and overloaded dependent members.
