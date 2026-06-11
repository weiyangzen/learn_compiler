# Research: sources/libabigail/tests/data/test-abidiff-exit/test-anon-types-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-anon-types-v0.c`
Baseline anonymous-type fixture compiled with `-fno-eliminate-unused-debug-types`, defining unnamed union/struct/enum objects plus `fun()`. Its purpose is to ensure readers/differs preserve anonymous type identity and content even when types are otherwise unused. Risk: anonymous entities with repeated field names are hard to match deterministically.
