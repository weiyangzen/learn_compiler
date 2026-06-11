# Research: sources/libabigail/tests/data/test-diff-filter/test-PR24731-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test-PR24731-v1.c`
Variant reorders union members to `a, s, c`. Study note: since union layout is order-insensitive, this should usually be filtered or ignored as non-ABI-significant.
