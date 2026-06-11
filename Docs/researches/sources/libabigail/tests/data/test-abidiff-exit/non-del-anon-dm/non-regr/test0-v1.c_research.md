# Research: sources/libabigail/tests/data/test-abidiff-exit/non-del-anon-dm/non-regr/test0-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/non-del-anon-dm/non-regr/test0-v1.c`
Refactored variant wraps the entire previous layout in an additional anonymous struct member, preserving visible field access. This targets a non-regression around “deleted anonymous data member” detection. Risk: readers that key too hard on nesting shape may report a false deletion/addition.
