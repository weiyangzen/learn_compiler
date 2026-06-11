# Research: sources/libabigail/tests/data/test-diff-suppr/test-has-strict-flexible-array-data-member-conversion-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test-has-strict-flexible-array-data-member-conversion-v1.c`
Variant changes trailing member to `int flex[];`. Risk/study note: many ABIs treat these as compatible under specific policies, so suppression is central.
