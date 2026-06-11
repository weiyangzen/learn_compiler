# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr2-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr2-v1.cc`
Variant changes the owner from `S` to `T`, producing `int T::* pm`. This isolates class-identity changes in pointer-to-member ABI. Risk: same underlying field type is insufficient for compatibility.
