# Research: sources/libabigail/tests/data/test-diff-suppr/test33-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test33-v1.cc`
Variant adds `int member1` to `to_suppress`, changes `method1` return type to `void`, and adds `int member1` to `to_keep` via the header. Study note: both classes change, but expected suppression likely targets only `to_suppress`.
