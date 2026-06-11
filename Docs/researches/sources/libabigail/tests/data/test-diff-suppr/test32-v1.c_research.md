# Research: sources/libabigail/tests/data/test-diff-suppr/test32-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test32-v1.c`
Variant changes `priv::foo()` to return `int` and `pub::bar()` to return `char`. Risk: public namespace change should remain visible even if private namespace changes are suppressed.
