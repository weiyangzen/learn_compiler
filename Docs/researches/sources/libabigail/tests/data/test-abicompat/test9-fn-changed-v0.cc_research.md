# Research: sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v0.cc`
Old provider returning `s.m0` from `foo(S&)`. This is the baseline C++ reference ABI. Study note: nothing else is exported, so any incompatibility stems from `S`’s layout.
