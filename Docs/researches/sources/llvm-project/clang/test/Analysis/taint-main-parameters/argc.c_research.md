# Research: sources/llvm-project/clang/test/Analysis/taint-main-parameters/argc.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/argc.c`
Purpose: verifies that with `assume-controlled-environment=false`, `argc` is treated as tainted but still constrained to be at least 1. The test expects a tainted out-of-bounds warning on `v[argc]` while suppressing divide-by-zero on `100 / argc`. Integration role: covers special taint seeding of `main` parameters plus diagnostic-note phrasing. Risk is conflating taintedness with impossible zero ranges.
