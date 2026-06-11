# Research: sources/libabigail/tests/data/test-diff-filter/test3-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test3-v0.cc`
Baseline where `foo(int,char)` is independent, but `bar(int,S&)` exposes small `struct S { char m1; }`. Integration role: compare added typedef/member noise while retaining some unchanged API.
