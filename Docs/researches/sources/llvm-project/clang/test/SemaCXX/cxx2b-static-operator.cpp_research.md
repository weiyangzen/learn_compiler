# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-static-operator.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-static-operator.cpp`
- Purpose: positive test for C++23 static call/subscript operators.
- Important symbols: `Foo::operator()(int,int)` and `Foo::operator[](int,int)` declared `static`.
- Dependencies/configuration: `-std=c++23`, `expected-no-diagnostics`.
- Integration role: checks object syntax still finds static operator overloads regardless of object cv-qualification.
- Risks/study notes: concise confirmation that member access syntax can target static operators without object-state dependence.
