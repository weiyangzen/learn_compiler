# Research: sources/llvm-project/clang/test/SemaCXX/redeclared-auto.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/redeclared-auto.cpp`
Negative test for redeclarations involving deduced `auto` variables, including globals, static data members, and extern declarations without initializers. Symbols `a`, `b`, `S::a`, and `S::b` cover redefinition and deduced-type mismatch scenarios. Integration role is `auto` deduction plus redeclaration checking; risk is that diagnostics depend on whether the earlier declaration fixed the type or only declared storage.
