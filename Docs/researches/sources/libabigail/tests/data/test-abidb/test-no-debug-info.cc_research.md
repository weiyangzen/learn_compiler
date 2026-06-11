# Research: sources/libabigail/tests/data/test-abidb/test-no-debug-info.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidb/test-no-debug-info.cc`
Minimal C++ TU with `struct S{int m0=0;}` and `fun(S&)`. This is likely used as a no-/low-debug-info fixture where only limited type info is available. Study note: the ABI surface is intentionally tiny so fallback readers can be evaluated cleanly.
