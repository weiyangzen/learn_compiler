# Research: sources/llvm-project/clang/test/Sema/arg-scope-c99.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arg-scope-c99.c`
Positive test for C99 VLA parameter scope. `bb(int sz, int ar[sz][sz])` confirms earlier parameters are visible in later parameter array bounds. It is a minimal scoping regression.
