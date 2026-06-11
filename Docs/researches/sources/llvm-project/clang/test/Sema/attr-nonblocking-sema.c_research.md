# Research: sources/llvm-project/clang/test/Sema/attr-nonblocking-sema.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-sema.c`
Purpose: C syntax/semantic gate for `nonblocking`, specifically requiring prototypes in C89. `noproto` and redeclared `f1` show that old-style declarations cannot carry the attribute; this is foundational validation before deeper effects analysis runs.
