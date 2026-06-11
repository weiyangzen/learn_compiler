# Research: sources/libabigail/tests/data/test-diff-dwarf/test11-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test11-v0.cc`
Baseline for nested array extent comparison. `struct S` has `m0[5][3]` and `m1[6][4]`; `foo(S&)` only preserves DWARF. Study note: both members are value arrays, so extents contribute directly to object layout.
