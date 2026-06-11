# Research: sources/llvm-project/clang/test/Sema/for.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/for.c`
C11/C23 conformance test for what declarations are permitted in the first clause of `for`. Functions `b1`-`b12` cover function declarations, `static`/`typedef`, anonymous struct/enum declarations, `_Thread_local`, and `_Static_assert`. Integration role is language-version gating for non-variable and non-local declarations in `for` initializers.
