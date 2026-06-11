# Research: sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v4.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v4.c`
Variant consumes multiple reserved slots with `correctly_inserted1/2/3` while preserving one remaining reserved field. This is a more complex positive case for region-based allowance. Risk: diff logic needs to understand multi-slot replacement, not just one-to-one substitution.
