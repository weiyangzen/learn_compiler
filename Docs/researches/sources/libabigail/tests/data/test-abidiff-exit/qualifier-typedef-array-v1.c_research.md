# Research: sources/libabigail/tests/data/test-abidiff-exit/qualifier-typedef-array-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/qualifier-typedef-array-v1.c`
New variant rewrites `struct S` fields to apply `const`/`volatile`/`restrict` explicitly at each typedef layer, with comments marking intended equivalence or change. Integration role is a normalization test against the typedef-heavy baseline. Study note: many fields should canonicalize the same, while selected ones should not.
