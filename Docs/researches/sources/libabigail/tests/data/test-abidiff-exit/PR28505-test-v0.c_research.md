# Research: sources/libabigail/tests/data/test-abidiff-exit/PR28505-test-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR28505-test-v0.c`
Old C fixture exporting `char* chop(char*)`. It isolates pointer target-type compatibility. Risk/study point: v1 changes both parameter and return from `char*` to `void*`, which may be source-tolerable but ABI-significant.
