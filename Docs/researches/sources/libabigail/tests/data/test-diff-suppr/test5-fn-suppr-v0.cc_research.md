# Research: sources/libabigail/tests/data/test-diff-suppr/test5-fn-suppr-v0.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test5-fn-suppr-v0.cc`
Purpose: C++ shared-library baseline for function-diff suppression. Important symbols are `S`, `bar(S*)`, and `bar(int, S)`; because one overload passes `S` by value, layout changes in `S` directly affect ABI and suppression matching.
