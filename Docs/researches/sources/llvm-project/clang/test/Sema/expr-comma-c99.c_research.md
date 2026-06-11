# Research: sources/llvm-project/clang/test/Sema/expr-comma-c99.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/expr-comma-c99.c`
C99 test for comma-operator result type in `sizeof`, specifically array/function decay behavior. `A/B/X/Y/Z` compare direct member access with comma expressions involving `foo().c` and `(a,b).c`. Integration role is language-version-sensitive value category/decay rules plus the “side effects in unevaluated context” warning.
