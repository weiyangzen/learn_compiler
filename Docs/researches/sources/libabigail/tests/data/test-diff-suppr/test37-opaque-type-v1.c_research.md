# Research: sources/libabigail/tests/data/test-diff-suppr/test37-opaque-type-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test37-opaque-type-v1.c`
Variant adds `char m3` to `opaque_struct`. Risk: comments note “weird” redundancy paths through typedefs and function types, so suppression graph handling is central.
