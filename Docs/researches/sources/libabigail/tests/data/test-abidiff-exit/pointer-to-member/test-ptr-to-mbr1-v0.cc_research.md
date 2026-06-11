# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr1-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr1-v0.cc`
Baseline pointer-to-data-member fixture with `int S::* pm = &S::m`. It encodes member type and owning class into the ABI-visible type of `pm`. Study note: pointer-to-member encodings are C++ ABI-specific and need dedicated coverage.
