# Research: sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v1.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v1.h`
Updated header where `struct S` gains `char m1` but `foo(struct S*)` stays unchanged. This is a pure pointee-layout ABI change. Study note: the new field is small, so padding/alignment effects are part of the test.
