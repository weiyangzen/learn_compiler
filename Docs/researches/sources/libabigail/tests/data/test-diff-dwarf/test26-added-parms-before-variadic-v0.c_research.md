# Research: sources/libabigail/tests/data/test-diff-dwarf/test26-added-parms-before-variadic-v0.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test26-added-parms-before-variadic-v0.c`
Baseline for variadic signature evolution. It defines `fun1`/`fun2` with `(const char*, ...)` and `fun3`/`fun4` with `(const char*, const int*, ...)`; bodies only touch named parameters to keep them emitted. Integration role: adding fixed parameters before `...`.
