# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test2-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test2-v1.cc`
New variant adds `char m2` to `base` before deriving `type`. Integration role is a non-regression/changed-layout case for inherited storage growth. Study note: the original `m1` still exists, but the class extent and base layout change.
