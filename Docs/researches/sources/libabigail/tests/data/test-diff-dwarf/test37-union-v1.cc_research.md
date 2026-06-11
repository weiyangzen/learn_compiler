# Research: sources/libabigail/tests/data/test-diff-dwarf/test37-union-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test37-union-v1.cc`
Variant adds nested `struct S` member `m2` to the union. Risk: union grows to accommodate `S`, altering layout while signature stays pointer-based.
