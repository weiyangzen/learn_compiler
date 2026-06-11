# Research: sources/libabigail/tests/data/test-abidiff-exit/test-non-leaf-array-v0.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-non-leaf-array-v0.c`
Purpose: baseline for a non-leaf change under a flexible/zero-length trailing array pattern. Key types are `struct buzz { int a; }` and `struct flexible { long count; struct buzz lightyear[0]; }`, with global `var` and by-value `fun(struct flexible)` ensuring the type is materialized. Dependencies are compiler support for zero-length arrays, which is a GNU extension rather than strict ISO C. Study note: the enclosing `struct flexible` header size stays stable even if `buzz` changes, making this a targeted test of nested non-leaf reporting.
