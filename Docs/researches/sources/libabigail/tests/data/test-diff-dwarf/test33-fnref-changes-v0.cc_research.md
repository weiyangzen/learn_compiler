# Research: sources/libabigail/tests/data/test-diff-dwarf/test33-fnref-changes-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test33-fnref-changes-v0.cc`
Reference-to-function analogue of the previous test. `class S` stores function references, `callback` is `int(&)(int)`, and helper functions expose those types in return/parameter positions. Study note: verifies that libabigail handles reference-wrapped function types separately from pointers.
