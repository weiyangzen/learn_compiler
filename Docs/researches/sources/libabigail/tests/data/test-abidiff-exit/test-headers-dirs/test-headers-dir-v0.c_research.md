# Research: sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/test-headers-dir-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/test-headers-dir-v0.c`
Baseline implementation including header B then A, defining the opaque structs and functions `foo`/`bar`. Its important role is making the cross-header typedef graph concrete in debug info. Study note: include order is part of the fixture contract because header A relies on B’s names.
