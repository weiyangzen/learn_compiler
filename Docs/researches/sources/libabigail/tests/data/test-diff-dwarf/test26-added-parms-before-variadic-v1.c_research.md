# Research: sources/libabigail/tests/data/test-diff-dwarf/test26-added-parms-before-variadic-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test26-added-parms-before-variadic-v1.c`
Variant inserts an extra named parameter before the ellipsis in each function. Risk: variadic ABI compatibility is subtle, so this isolates fixed-parameter growth ahead of `...`.
