# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test2-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test2-v0.cc`
Same baseline shape as test1-v0: direct data members in `type`, returned via `foo(type&)`. It exists to contrast with a base-class refactor that also adds a member. Risk: old layout is simple and tightly packed.
