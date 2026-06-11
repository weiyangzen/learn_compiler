# Research: sources/libabigail/tests/data/test-diff-suppr/test47-non-reachable-types-v1.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test47-non-reachable-types-v1.c`
Purpose: variant of the previous file where only unreachable private-only types change. `reachable_struct1` and exported `foo` stay stable, while `unreachable_struct2` gains `char m2` and `unreachable_struct3` replaces `unreachable_struct1`; risk under test is false-positive ABI reporting for types not reachable from exported symbols.
