# Research: sources/libabigail/tests/data/test-diff-dwarf/test1-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test1-v0.cc`
Small struct-layout baseline. `struct S` has `char m0; int m1;` and `foo(S&)` forces type emission. Study note: field order and padding are the ABI payload here.
