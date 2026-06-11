# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test4-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test4-v1.cc`
New variant splits storage into `base{int m0; float m2;}` and derived `type{char m3;}`, with `foo` now returning `m0`. Integration role is a strong behavior/layout change case. Study note: even though the symbol name is stable, both the accessed member and class organization differ.
