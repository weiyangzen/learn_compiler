# Research: sources/llvm-project/clang/test/CodeGenCXX/atomic-builtin-compound-assignment-overload.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-builtin-compound-assignment-overload.cpp`
- Purpose: Confirms compound assignments on `_Atomic unsigned` with enum RHS lower to atomic RMW operations in C++.
- Key points: `+=` becomes `atomicrmw add` and `|=` becomes `atomicrmw or`, across globals, references, and `volatile` references. Study note: this checks overloaded builtin selection rather than user-defined operators.
