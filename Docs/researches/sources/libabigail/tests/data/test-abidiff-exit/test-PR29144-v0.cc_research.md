# Research: sources/libabigail/tests/data/test-abidiff-exit/test-PR29144-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR29144-v0.cc`
Baseline multiple-inheritance layout fixture with `D : A, B, C` and global variable `order`. Important symbols are the class definitions and instantiated global. Risk: base-class order affects object layout even without methods.
