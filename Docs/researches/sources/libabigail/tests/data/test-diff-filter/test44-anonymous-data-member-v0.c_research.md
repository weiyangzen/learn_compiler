# Research: sources/libabigail/tests/data/test-diff-filter/test44-anonymous-data-member-v0.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test44-anonymous-data-member-v0.c`
Anonymous-member baseline. `S1` has anonymous union `{ int b; float c; }`; `S2` has anonymous struct `{ int b; float c; }`; `foo`/`bar` access `b`. Integration role: compare adding a member inside anonymous aggregates.
