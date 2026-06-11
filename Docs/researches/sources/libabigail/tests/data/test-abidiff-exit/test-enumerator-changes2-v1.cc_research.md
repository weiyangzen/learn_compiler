# Research: sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes2-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes2-v1.cc`
Variant renames all enumerators to `FIRST_ENUMERATOR`..`FIFTH_ENUMERATOR` but preserves values. Integration role is to separate name churn from numeric churn. Risk: ABI tools need a policy on whether enumerator names are ABI-significant.
