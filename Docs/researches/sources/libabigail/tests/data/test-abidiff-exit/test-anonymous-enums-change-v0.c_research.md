# Research: sources/libabigail/tests/data/test-abidiff-exit/test-anonymous-enums-change-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-anonymous-enums-change-v0.c`
Baseline file with several anonymous enums, some bound to variables (`v0`,`v1`,`v2`) and some standalone. It is compiled with debug-type retention to test matching of anonymous enums across reordering/content changes. Risk: multiple unnamed enums in one TU are easy to confuse.
