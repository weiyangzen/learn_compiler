# Research: sources/libabigail/tests/data/test-diff-suppr/PR31646/test-PR31646-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/PR31646/test-PR31646-v0.cc`
Baseline opaque-pointer suppression test. `opaque` has two ints, `type` holds `opaque*`, and `fun(type&)` returns `opaque*`. Integration role: compare opaque pointee growth plus function return-type change.
