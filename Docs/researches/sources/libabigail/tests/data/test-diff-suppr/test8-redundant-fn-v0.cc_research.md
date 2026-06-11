# Research: sources/libabigail/tests/data/test-diff-suppr/test8-redundant-fn-v0.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test8-redundant-fn-v0.cc`
Purpose: baseline for redundant function reporting/suppression. Both `foo(S*)` and `bar(S&)` reference the same `struct S`, so one type change may generate repeated diagnostics unless deduplicated.
