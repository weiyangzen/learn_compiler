# Research: sources/libabigail/tests/data/test-abidiff-exit/test2-filtered-removed-fns-v0.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test2-filtered-removed-fns-v0.c`
Purpose: baseline for a function-removal test that is meant to interact with filtering rules. It exports two no-op functions, `to_erase()` and `to_keep()`, and the compile comment indicates simple debug-object generation. Dependencies are minimal C symbol emission only. Study note: the naming strongly suggests downstream test logic filters out the removed symbol so exit-status behavior can be checked.
