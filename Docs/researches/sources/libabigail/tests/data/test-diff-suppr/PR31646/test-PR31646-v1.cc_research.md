# Research: sources/libabigail/tests/data/test-diff-suppr/PR31646/test-PR31646-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/PR31646/test-PR31646-v1.cc`
Variant adds `char m_inserted` to `opaque` and changes `fun(type&)` to return `void`. Risk: combines suppressible pointee change with non-suppressible function-signature change.
