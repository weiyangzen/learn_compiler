# Research: sources/libabigail/tests/data/test-abidiff-exit/non-del-anon-dm/non-regr/test0-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/non-del-anon-dm/non-regr/test0-v0.c`
Baseline C struct with anonymous subobjects: an outer `type` contains `m0`, an anonymous struct with anonymous unions plus `m1`, and trailing `float m2`; `foo(type*)` uses it. Integration role is a reference for anonymous-data-member normalization. Study note: access paths exist through anonymous layers, which diff logic must preserve.
