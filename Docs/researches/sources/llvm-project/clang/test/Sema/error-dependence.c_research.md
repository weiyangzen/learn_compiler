# Research: sources/llvm-project/clang/test/Sema/error-dependence.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/error-dependence.c`
Recovery-AST test ensuring one primary error does not cause bogus follow-on diagnostics with “dependent” placeholder types. `call`, `test1`, and `test2` intentionally under-call a function and misuse a builtin, and the study value is the absence of extra invalid-type complaints. Integration role is error-recovery hygiene.
