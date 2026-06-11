# Research: sources/llvm-project/clang/test/Sema/c11-typedef-redef.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c11-typedef-redef.c`
Purpose: C11 typedef redefinition rules, especially for variably modified types. Top-level simple typedef redeclarations are accepted, but inside `f(int N)` repeated typedefs of `int[N]` and aliases to such VLAs must error as redefinitions of variably modified types. Integration role: type system and scope-rule coverage for C11. Study note: the important distinction is ordinary compatible typedef redeclaration versus VLA-based typedefs, which carry runtime-dependent identity.
