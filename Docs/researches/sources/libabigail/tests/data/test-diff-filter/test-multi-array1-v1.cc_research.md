# Research: sources/libabigail/tests/data/test-diff-filter/test-multi-array1-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test-multi-array1-v1.cc`
Variant changes global shape to `tab[3][4]` but leaves `foo()` indexing `tab[3][2]`. Study note: source correctness is secondary; ABI interest is the global array type change.
