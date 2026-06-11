# Research: sources/libabigail/tests/data/test-read-dwarf/test24-drop-fns.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/test24-drop-fns.cc`
Purpose: fixture for dropping or filtering standard-library functions from ABI views. User-defined symbols are `foo(const string&)` and `bar(const string&)`; dependencies are `<iostream>`, `<sstream>`, and `<string>`, and these headers intentionally pull in a large transitive std ABI surface.
