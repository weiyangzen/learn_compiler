# Research: sources/libabigail/tests/data/test-abidiff-exit/test-decl-struct-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-decl-struct-v1.c`
Variant defines `embodied { int y; }` and makes `disembodied` opaque. This flips the completeness relationship while preserving function forms. Risk: debug/type readers must not collapse opaque and complete struct types just because pointer signatures are unchanged.
