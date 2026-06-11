# Research: sources/libabigail/tests/data/test-diff-filter/test3-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test3-v1.cc`
Variant adds typedef `Char`, member `m0`, typedef `Int`, and uses `Int` in `foo`. Risk: `bar` sees real struct growth; `foo` may be typedef-only equivalent.
