# Research: sources/libabigail/tests/data/test-abidiff/test-PR27985-v0.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-PR27985-v0.c`
Purpose: baseline for pointer-to-changed-leaf handling. `struct leaf` contains `int numbers[2]`; `struct node` contains only `struct leaf* ptr`; `foo(struct node*)` keeps `node` live. Dependencies are straightforward C array and pointer type emission. Study note: because `node` points to `leaf` instead of embedding it, later `leaf` size changes should not directly resize `node`, making this a good indirection test.
