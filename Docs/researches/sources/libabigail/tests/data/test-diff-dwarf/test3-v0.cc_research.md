# Research: sources/libabigail/tests/data/test-diff-dwarf/test3-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test3-v0.cc`
Baseline nested-typedef/member-use fixture. `C0` defines `typedef int Int` and member `m0`; `C1::foo(C0&)` references the type. Integration role: compare added member inside `C0` while preserving typedef spelling.
