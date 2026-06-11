# Research: sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp-v0.cc`
Old provider library defining `libapp::{S0,S1,S2,S3}`, factories/destructors, and `fun0`..`fun3`. Integration role is the baseline ABI for function and type-change compatibility tests. Study note: all structs are single-`int` layouts, so v1 can introduce layout growth and symbol removal cleanly.
