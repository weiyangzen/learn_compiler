# Research: sources/libabigail/tests/data/test-diff-dwarf/test38-union-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test38-union-v0.cc`
Baseline union with members `int m0`, `char m1`, `S m2`. Purpose is compare member removal without changing the largest member type. Integration role: report semantic change even if size may remain dominated by `S`.
