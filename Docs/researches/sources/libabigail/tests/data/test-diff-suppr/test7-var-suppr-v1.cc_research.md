# Research: sources/libabigail/tests/data/test-diff-suppr/test7-var-suppr-v1.cc

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test7-var-suppr-v1.cc`
Purpose: changed-layout counterpart for versioned variables. `S0` and `S1` both gain a leading `char inserted_member` while exported globals `var0`/`var1` keep the same names and symbol versions; this isolates pointee-type ABI change on variables.
