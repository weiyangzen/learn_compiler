# Research: sources/llvm-project/clang/test/Modules/redecl-found-building-chains.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/redecl-found-building-chains.cpp`
Purpose: no-diagnostics regression for finding redeclarations while building chained modules from `Inputs/redecl-found-building-chains`. Visible symbols are globals `n`, `m`, include `d.h`, and instance `A a;`. Integration role is stable declaration chaining during module construction.
