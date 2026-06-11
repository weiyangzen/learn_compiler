# Research: sources/libabigail/tests/data/test-read-dwarf/test0.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/test0.cc`
Purpose: broad C++ DWARF fixture with namespaces, varargs, references, enums, typedefs, and private static function filtering. `ns0::foo`, `bar`, `baz`, `bar2`, `baz2`, `global`, and `main` are the visible surface; `this_should_not_be_seen_by_bidw` is explicitly a negative-control symbol.
