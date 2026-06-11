# Research: sources/libabigail/tests/data/test-diff-filter/test47-filter-void-ptr-change-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test47-filter-void-ptr-change-v1.c`
Variant changes `S0::m0` to `int*` and `POINTER` to `const char*`. Study note: many filters treat `void*` specially, so this checks that real pointee typing changes are still visible.
