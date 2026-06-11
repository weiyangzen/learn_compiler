# Research: sources/libabigail/tests/data/test-diff-dwarf/test10-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test10-v0.cc`
Array/pointer-member baseline. `struct S` contains `int m0[5][3]` and `int *m1[10]`; `foo(S&)` anchors the type. Study note: both array extents and pointed-to type matter.
