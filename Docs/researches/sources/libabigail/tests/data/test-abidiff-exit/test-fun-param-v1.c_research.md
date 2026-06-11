# Research: sources/libabigail/tests/data/test-abidiff-exit/test-fun-param-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-fun-param-v1.c`
Variant extends `bind_class` with two extra parameters. This isolates a nested function-type ABI change while keeping the containing struct and surrounding callbacks stable. Risk: tooling must report the change on the member function type, not as a generic struct mismatch only.
