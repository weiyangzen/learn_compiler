# Research: sources/libabigail/tests/data/test-diff-filter/test45-basic-type-change-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test45-basic-type-change-v0.cc`
Baseline for non-redundant basic-type changes. `S0`, `S1`, `S2` each hold `int* m0`; functions return `int&`, `int*`, `const int`, and `int`. Integration role: ensure leaf basic-type changes are not incorrectly marked redundant just because multiple user-defined types share them.
