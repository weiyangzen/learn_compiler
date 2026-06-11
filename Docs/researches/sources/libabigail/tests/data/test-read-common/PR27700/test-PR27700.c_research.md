# Research: sources/libabigail/tests/data/test-read-common/PR27700/test-PR27700.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-common/PR27700/test-PR27700.c`
Purpose: object-file fixture compiled with both CTF and DWARF, per the comment. Exported `foo(enum foo*)` makes the `enum foo` from `include-dir/priv.h` reachable; study note is that header-origin attribution matters here more than behavior.
