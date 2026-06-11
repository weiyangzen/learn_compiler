# Research: sources/libabigail/tests/data/test-diff-suppr/test47-non-reachable-types-v0.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test47-non-reachable-types-v0.c`
Purpose: baseline for suppression of ABI diffs on non-reachable types. Exported surface is only `foo(struct reachable_struct1*)`; `unreachable_struct1`/`unreachable_struct2` are used only inside `static` `private_func`, so study note is that their layout should be debug-info-visible but not part of the public reachable ABI.
