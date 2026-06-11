# Research: sources/libabigail/tests/data/test-diff-suppr/test1-typedef-suppr-v0.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test1-typedef-suppr-v0.c`
Baseline typedef-targeted suppression test. Header exposes `a_type` via typedef and `b_type` by tag only; source defines both with `int m_int` and exports `foo(a_type*)`, `bar(struct b_type*)`. Integration role: selective suppression by typedef name versus raw struct name.
