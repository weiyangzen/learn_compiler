# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr4-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr4-v1.cc`
Variant changes `pm` to `&S::m1`, keeping the owner class constant but changing target member type and offset. This tests whether member selection itself is surfaced in diffs. Risk: same owner does not make pointer-to-member interchangeable.
