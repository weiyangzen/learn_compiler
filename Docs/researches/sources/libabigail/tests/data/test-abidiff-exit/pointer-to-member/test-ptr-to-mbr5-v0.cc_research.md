# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr5-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr5-v0.cc`
Baseline with `auto pm = &S::m0` where `S` has two `int` members. This isolates member-offset identity when types are equal. Study note: unlike test4, only the selected member changes across the pair.
