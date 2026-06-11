# Research: sources/libabigail/tests/data/test-diff-suppr/test6-fn-suppr-v0.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test6-fn-suppr-v0.cc`
Purpose: baseline for function suppression with versioned symbols. Visible items are `bar(S&)` versioned via `asm(".symver ...@VERSION_1.0")`, plus `bar(S1*)` and `bar(int, S2**)`; config note is the required linker version script in the compile comment.
