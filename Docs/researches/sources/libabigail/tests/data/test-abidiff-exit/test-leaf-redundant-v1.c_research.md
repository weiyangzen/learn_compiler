# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-redundant-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-redundant-v1.c`
Variant renames/redefines the structs (`stn1`,`stn2`) and changes their layouts, while keeping four corresponding functions. Integration role is to verify that `--leaf-changes-only` implies redundancy handling but still reports each function completely. Risk: overzealous deduplication could hide relevant function-level context.
