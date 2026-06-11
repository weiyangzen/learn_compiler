# Research: sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v0.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v0.h`
Old header defining `S{int m0;}` with an inline default constructor plus `foo(S&)`. It exposes full object layout to the consumer. Risk: v1 adds a second member but keeps the same reference signature.
