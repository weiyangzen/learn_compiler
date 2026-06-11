# Research: sources/libabigail/tests/data/test-abicompat/test5-fn-changed-app.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-app.cc`
C++ app using `S0`, `S1`, `bar`, and `foo` from the v0 header. It exercises both pointer-parameter and return-value paths through the changed structs. Study note: unlike test0, the app sees full struct definitions, so layout changes are part of the consumer compile-time contract.
