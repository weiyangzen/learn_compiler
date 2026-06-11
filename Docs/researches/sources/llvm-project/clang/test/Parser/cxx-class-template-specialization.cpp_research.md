# Research: sources/llvm-project/clang/test/Parser/cxx-class-template-specialization.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-class-template-specialization.cpp`
- Purpose: rejects `class A::f<int>;` where `f` is a function template, not a class template.
- Key items: `struct A { template<typename T> void f(); };`.
- Role / risks / notes: narrow name-kind validation test for parser/sema at explicit-specialization syntax points.
