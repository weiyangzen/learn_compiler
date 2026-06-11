# Research: sources/libabigail/tests/data/test-read-dwarf/test23-first-tu.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/test23-first-tu.cc`
Purpose: first translation unit in a multi-TU C++ standard-library debug-types-section fixture. It uses `std::string` and `std::cout` in `emit(string&)`, so the linked library carries repeated std type info across TUs.
