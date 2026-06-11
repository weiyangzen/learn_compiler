# Research: sources/libabigail/tests/data/test-read-ctf/test-array-size.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-array-size.c`
Purpose: fixed-size and zero-length array fixture. Globals `foo[2]`, `bar[1]`, and `baz[0]` let the reader distinguish normal bounds from GNU zero-length trailing-array style.
