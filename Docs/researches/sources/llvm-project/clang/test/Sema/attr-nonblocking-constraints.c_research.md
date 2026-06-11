# Research: sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints.c`
Purpose: C89 constraint test for `nonblocking` on no-prototype functions, explicit `blocking` declarations, and library calls like `longjmp`. Dependencies/config include `-Wfunction-effects` and `<setjmp.h>`; the study note is that lack of a prototype does not automatically make a callee unsafe if its definition is inferably trivial, but explicit `blocking` and known control-transfer functions do.
