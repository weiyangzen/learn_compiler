# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr3-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr3-v0.cc`
Baseline `auto pm = &S::m` lets the compiler deduce `int S::*`. Its purpose is to ensure inferred types are still represented correctly by ABI tooling. Study note: there is no explicit type spelling to rely on in debug info.
