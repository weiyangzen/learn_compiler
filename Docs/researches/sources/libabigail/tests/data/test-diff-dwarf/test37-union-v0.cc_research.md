# Research: sources/libabigail/tests/data/test-diff-dwarf/test37-union-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test37-union-v0.cc`
Baseline union ABI fixture. `union some_union_type` has `int m0` and `char m1`; `foo(some_union_type*)` exports usage. Study note: union size/alignment are driven by max member.
