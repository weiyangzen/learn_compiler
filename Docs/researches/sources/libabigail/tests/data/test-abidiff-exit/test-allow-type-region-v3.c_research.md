# Research: sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v3.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v3.c`
Variant adds `incorrectly_inserted` after `m1` but retains all reserved fields, effectively increasing the structure rather than consuming reserved slots. Integration role is another negative case. Study note: reserved members must be consumed/replaced, not simply accompanied.
