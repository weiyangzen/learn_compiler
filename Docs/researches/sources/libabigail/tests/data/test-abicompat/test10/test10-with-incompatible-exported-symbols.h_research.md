# Research: sources/libabigail/tests/data/test-abicompat/test10/test10-with-incompatible-exported-symbols.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test10/test10-with-incompatible-exported-symbols.h`
New public header for the incompatible provider, mirroring the pointer-returning accessors. Its object layout stays the same, which isolates the test to exported method signatures. Study note: this is a clean “same class, same fields, changed member-function ABI” case.
