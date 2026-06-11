# Research: sources/libabigail/tests/data/test-diff-dwarf/test39-union-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test39-union-v1.cc`
Variant extends nested `S` with `char S_member2`. Risk: union may retain same max alignment class but still changes size/layout through the nested aggregate.
