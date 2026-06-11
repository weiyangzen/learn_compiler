# Research: sources/llvm-project/clang/test/CodeGen/static-local-union.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/static-local-union.c`
Purpose: smoke test for static local initialization of an anonymous union array. `a()` defines `static union{int a;} r[2] = {1,2};` and returns `r[1].a`. Risk is aggregate constant formation for anonymous union arrays.
