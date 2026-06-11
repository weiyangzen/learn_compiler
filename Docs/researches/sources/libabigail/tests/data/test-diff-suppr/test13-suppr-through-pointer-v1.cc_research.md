# Research: sources/libabigail/tests/data/test-diff-suppr/test13-suppr-through-pointer-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test13-suppr-through-pointer-v1.cc`
Variant adds `char m1` to `S`. Risk: suppression might hide pointer-mediated impacts but not value-passed ones, depending on policy.
