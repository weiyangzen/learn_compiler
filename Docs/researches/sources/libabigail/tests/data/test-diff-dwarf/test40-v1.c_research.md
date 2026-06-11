# Research: sources/libabigail/tests/data/test-diff-dwarf/test40-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test40-v1.c`
Variant adds leading `inserted_member` to `S1`, removes leading `to_remove` from `S2`, and changes `S3::to_change` from `int` to `unsigned`. Study note: functions still read the same named fields, isolating structural ABI drift from behavioral changes.
