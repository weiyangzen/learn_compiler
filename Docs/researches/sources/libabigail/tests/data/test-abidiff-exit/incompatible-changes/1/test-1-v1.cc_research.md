# Research: sources/libabigail/tests/data/test-abidiff-exit/incompatible-changes/1/test-1-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/incompatible-changes/1/test-1-v1.cc`
New version inserts `int inserted` before existing `S0` members while keeping `fun0()` unchanged textually. Integration role is an obvious incompatible-by-value return change. Risk: leading insertions perturb offsets, size, and calling convention details.
