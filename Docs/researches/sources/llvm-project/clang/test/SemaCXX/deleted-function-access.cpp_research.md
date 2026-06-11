# Research: sources/llvm-project/clang/test/SemaCXX/deleted-function-access.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deleted-function-access.cpp`
Purpose: ensures deleted virtual member functions remain inaccessible at call sites even from within the class. The entire test is `S::f() = delete` and `S::g() { f(); }`. Integration role: tiny access/use regression for deleted members; risk is accidentally allowing direct member calls during class-body analysis.
