# Research: sources/libabigail/tests/data/test-abidiff-exit/test2-filtered-removed-fns-v1.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test2-filtered-removed-fns-v1.c`
Purpose: filtered-removal counterpart where `to_erase()` has been deleted and only `to_keep()` remains. The file keeps the same compile-mode comment and otherwise changes nothing. Integration role is to verify that a removed function can be ignored or specially treated when external filters are applied. Risk/study note: without the harness configuration this file alone is ambiguous; the test meaning depends on the filter setup, not on the source itself.
