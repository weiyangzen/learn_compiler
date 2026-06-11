# Research: sources/llvm-project/clang/test/SemaCXX/constructor-recovery.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constructor-recovery.cpp`
Purpose: minimal recovery test for illegal virtual constructors. `struct C { virtual C() = 0; }` must diagnose the invalid declaration, and later `C c;` must still produce a sane constructor-viability error instead of cascading badly. Integration role is parser/sema recovery on a single invalid constructor form.
