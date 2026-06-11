# Research: sources/libabigail/tests/data/test-read-ctf/test-conflicting-type-syms-b.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-conflicting-type-syms-b.c`
Purpose: counterpart to the previous conflict test. It reuses typedef names but exports variable `b` and `ignore1`, helping multi-object readers distinguish symbols from reused typedef identities.
