# Research: sources/libabigail/tests/data/test-diff-suppr/test48-soname-abixml-v1.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test48-soname-abixml-v1.c`
Purpose: changed-layout counterpart to `v0`. `struct S` adds `char m1` while `foo(struct S*)` remains the same symbol, so the file isolates a pure type-layout ABI change behind a stable function signature.
