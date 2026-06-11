# Research: sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v0.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v0.h`
Old header defining `struct S { int m0; }` and `foo(struct S*)`. It fixes the consumer’s compile-time view of the pointee layout. Risk: v1 adds a trailing field, changing size/alignment while keeping the function prototype textually identical.
