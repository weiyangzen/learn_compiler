# Research: sources/libabigail/tests/data/test-read-dwarf/PR29443-missing-xx.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/PR29443-missing-xx.cc`
Purpose: anonymous-member name collision fixture. `struct A` contains an anonymous struct with field `xx`, and there is also a global `int xx`; the reader must distinguish injected anonymous-member names from unrelated globals.
