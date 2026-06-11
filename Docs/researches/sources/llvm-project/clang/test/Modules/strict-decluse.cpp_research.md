# Research: sources/llvm-project/clang/test/Modules/strict-decluse.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/strict-decluse.cpp`
Purpose: ordinary strict-decluse test on an indirectly-used module chain. Important includes are `g.h`, `e.h`, illegal `f.h`, illegal `i.h`, and final expression `g1 + e + f + aux_i`. Integration role is enforcing direct dependency declarations in modular builds.
