# Research: sources/libabigail/tests/data/test-abidiff-exit/test-fam1-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-fam1-v0.c`
Baseline flexible-array-member fixture with `struct foo { int member0; char pad[]; }` and `foo(struct foo*)`. It is intended for suppression/compatibility logic around FAM growth. Study note: `pad[]` is a true flexible array member.
