# Research: sources/libabigail/tests/data/test-diff-filter/test25-cyclic-type-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test25-cyclic-type-v0.cc`
Cyclic-type baseline with `struct S { int m0; S* m2; }` and `foo(S&)`. Integration role: compare recursive leaf growth while avoiding infinite diff traversal.
