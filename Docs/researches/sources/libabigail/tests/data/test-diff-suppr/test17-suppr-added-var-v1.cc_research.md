# Research: sources/libabigail/tests/data/test-diff-suppr/test17-suppr-added-var-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test17-suppr-added-var-v1.cc`
Variant adds `char m1` to `S` and new global `int var1`. Risk: suppression may target the added variable but not the changed pointee type.
