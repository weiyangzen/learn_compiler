# Research: sources/libabigail/tests/data/test-abidiff-exit/test-changed-var-1-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-changed-var-1-v1.cc`
Variant changes `S0` by inserting `long long added_member` and changes `S1::m1` from `int` to `unsigned int`, while keeping global names `v0` and `v1`. Study note: this creates two independent global-type changes in one TU. Risk: signedness-only changes can be easy to underreport.
