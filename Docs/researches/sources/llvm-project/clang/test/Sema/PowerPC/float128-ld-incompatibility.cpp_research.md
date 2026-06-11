# Research: sources/llvm-project/clang/test/Sema/PowerPC/float128-ld-incompatibility.cpp

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/float128-ld-incompatibility.cpp`
Purpose: on PPC with distinct `long double` and `__float128`, verify they do not implicitly interoperate. Important symbols are `qf`, `ldf`, `test1`, `test2`, and `test3`, which cover init, assignment, arithmetic, and conditional expressions. Role: protects type-system separation where some targets historically conflate these types.
