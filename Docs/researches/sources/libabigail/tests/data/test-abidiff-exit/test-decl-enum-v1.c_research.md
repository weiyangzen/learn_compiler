# Research: sources/libabigail/tests/data/test-abidiff-exit/test-decl-enum-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-decl-enum-v1.c`
Variant defines `embodied_enum { Y }` and leaves `disembodied_enum` forward-declared only. This inverts the completeness state of both enums while keeping function signatures textually similar. Risk: diff logic must distinguish declaration-vs-definition changes even through pointers.
