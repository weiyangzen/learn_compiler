# Research: sources/libabigail/tests/data/test-abidiff-exit/PR28505-test-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR28505-test-v1.c`
New variant exporting `void* chop(void*)`. Integration role is testing whether `abidiff` classifies pointer generalization correctly. Risk: even if callers cast freely, symbol type information changed on both input and output sides.
