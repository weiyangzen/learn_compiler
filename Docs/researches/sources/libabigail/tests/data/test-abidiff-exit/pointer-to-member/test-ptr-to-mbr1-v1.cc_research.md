# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr1-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr1-v1.cc`
New variant changes the member type to `char`, so `pm` becomes `char S::*`. Integration role is testing pointer-to-member type change without changing owner class identity. Risk: same member name does not imply same member-pointer ABI.
