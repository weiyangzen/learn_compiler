# Research: sources/libabigail/tests/data/test-read-btf/test1.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-btf/test1.c`
Purpose: BTF fixture for forward declarations and opaque pointer use. `struct S`/`union U` are forward-declared then typedef’d, and `fn0(S*, U*)` uses them without definitions; study note is that the reader must preserve incomplete types cleanly.
