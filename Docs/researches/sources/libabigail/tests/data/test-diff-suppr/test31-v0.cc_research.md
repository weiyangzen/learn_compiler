# Research: sources/libabigail/tests/data/test-diff-suppr/test31-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test31-v0.cc`
Namespace-based suppression baseline. Hidden namespace type `hidden::S0` has `int m0`; public namespace only exposes `visible::bar(int)` which internally constructs and passes `S0`. Integration role: suppress internal namespace-only type changes.
