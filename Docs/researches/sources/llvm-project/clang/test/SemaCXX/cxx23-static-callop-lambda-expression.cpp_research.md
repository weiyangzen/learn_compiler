# Research: sources/llvm-project/clang/test/SemaCXX/cxx23-static-callop-lambda-expression.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx23-static-callop-lambda-expression.cpp`
Purpose: checks C++23 `static` lambda call operators, especially conversion to function pointers and interaction with `consteval`. Important symbols are `lstatic` variants and assignments to `int (*)(void)`. Integration role is lambda lowering/Sema coverage; risk is incorrectly allowing address-taking of `static consteval` call operators.
