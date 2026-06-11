# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr5-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr5-v1.cc`
Variant switches to `&S::m1` while the member type remains `int`. Integration role is testing whether offset/field identity differences are caught even when the pointed-to type is unchanged. Risk: simplistic type-only comparison would miss this.
