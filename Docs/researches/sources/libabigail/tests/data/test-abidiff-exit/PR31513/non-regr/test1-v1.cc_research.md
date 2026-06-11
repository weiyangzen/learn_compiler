# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test1-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test1-v1.cc`
Refactored variant introducing `base{int m0; char m1;}` and making `type : public base`. The exported function still reads `m1` through `type&`. Study note: this checks whether inheritance refactoring with preserved effective layout is reported sensibly.
