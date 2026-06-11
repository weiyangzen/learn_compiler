# Research: sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v1.c`
Variant replaces `rh_kabi_reserved1` with `correctly_inserted` and also grows `C1` with `wrongly_inserted`. It represents a simple “consume one reserved slot” case plus a deliberately bad side change. Study note: only the reserved-region mutation should be suppressible.
