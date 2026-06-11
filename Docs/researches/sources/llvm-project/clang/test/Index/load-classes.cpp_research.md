# Research: sources/llvm-project/clang/test/Index/load-classes.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/load-classes.cpp`
Class-member load-source regression with rich member variety. `struct X` covers converting/copy constructors, destructor, conversion operator, const/static member functions, member templates, virtual and pure virtual methods, friend functions/templates, and friend class declarations, plus an out-of-line constructor definition. Integration checks access specifiers, abstract-class marking, friend emission, and several areas marked by `FIXME` where `TypeRef` output is missing.
