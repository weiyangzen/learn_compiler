# Research: sources/libabigail/tests/data/test-abidiff-exit/incompatible-changes/1/test-1-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/incompatible-changes/1/test-1-v0.cc`
Baseline object-return fixture with `struct S0{int m0; char m1;}` and `S0 fun0()`. Returning aggregates by value makes layout directly ABI-relevant. Study note: this is a clean old-side case for inserted-leading-member incompatibility.
