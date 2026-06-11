# Research: sources/libabigail/tests/data/test-diff-filter/test38/Makefile

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test38/Makefile`
Build script for executable-order/package filtering test. It compiles `test38-a.c`, `test38-b.c`, `test38-c.c` and links `test38-v0` with object order `a b c` and `test38-v1` with `a c b`; integration role is checking whether object/link order affects discovered ABI when opaque internal helper types differ. Study note: `test38.h` is the only shared public header.
