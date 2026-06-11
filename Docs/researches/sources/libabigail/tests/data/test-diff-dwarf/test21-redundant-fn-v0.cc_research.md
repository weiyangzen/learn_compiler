# Research: sources/libabigail/tests/data/test-diff-dwarf/test21-redundant-fn-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test21-redundant-fn-v0.cc`
Baseline for redundant function-diff marking. `struct S { int m0; }` is used by both `foo(S*)` and `bar(S&)`. Study note: when `S` changes, reports should avoid noisy duplication across both functions.
