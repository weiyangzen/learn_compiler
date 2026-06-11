# Research: sources/llvm-project/clang/test/Analysis/divzero-tainted-div-difference.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/divzero-tainted-div-difference.c`
Compares two checker outcomes on tainted divisors. With `core`, a proven-zero path should yield a definite divide-by-zero warning; with `optin.taint.TaintedDiv`, an unknown tainted divisor should instead yield the weaker tainted-value warning.
