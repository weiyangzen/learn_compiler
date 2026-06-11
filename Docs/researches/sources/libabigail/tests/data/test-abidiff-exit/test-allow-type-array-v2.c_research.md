# Research: sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v2.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v2.c`
Variant inserts `wrongly_inserted` before `m1`, leaving reserved bytes untouched. Integration role is to show that not all additions near reserved arrays are acceptable. Risk: member position, not just aggregate size, matters.
