# Research: sources/libabigail/tests/data/test-abicompat/test10/test10-with-exported-symbols.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test10/test10-with-exported-symbols.cc`
Baseline provider implementing `some_type` accessors with value returns: `int get_first_member()` and `char get_second_member()`. The exported symbols encode the original C++ member-function ABI. Risk/study point: this pairs with a header-defined object layout, so return-type changes are isolated from field layout changes.
