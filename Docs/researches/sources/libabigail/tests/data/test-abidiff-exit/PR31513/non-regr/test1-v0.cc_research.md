# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test1-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test1-v0.cc`
Baseline inheritance-regression fixture where `type` directly owns `int m0; char m1;` and `foo(type&)` returns `m1`. Integration role is old-side layout for a “should not regress” comparison. Risk/study point: v1 moves these members into a base class without changing their order.
