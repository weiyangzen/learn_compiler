# Research: sources/libabigail/tests/data/test-read-dwarf/test6.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/test6.cc`
Purpose: fixture for `STB_GNU_UNIQUE`-related symbols. `B::foo()` uses a function-local static `A a`, template `C<T>` has static member `bar`, and exported functions `bar()` and `bleh()` force both patterns into emitted symbols/debug info.
