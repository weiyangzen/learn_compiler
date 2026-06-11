# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr4-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr4-v0.cc`
Baseline pointer-to-member selecting `&S::m0` from `struct S{int m0; double m1;}`. It establishes owner and one specific member offset/type. Study note: both members coexist, so v1 can switch target within the same class.
