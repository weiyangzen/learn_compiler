# Research: sources/libabigail/tests/data/test-read-dwarf/test7.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/test7.cc`
Purpose: DWARF analogue of the array-rich struct fixture. `S` contains many array forms including flexible-array-style `f[]`, and `foo(S&)` exposes the type; risk is reconstructing trailing unsized arrays in C++ debug info.
