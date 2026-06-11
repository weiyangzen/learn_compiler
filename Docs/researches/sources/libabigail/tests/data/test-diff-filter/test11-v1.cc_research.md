# Research: sources/libabigail/tests/data/test-diff-filter/test11-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test11-v1.cc`
Variant adds `unsigned m2` to `S0` while `S1` and the function signatures stay the same. Risk: filtering may choose to report only the leaf type or both leaf and function.
