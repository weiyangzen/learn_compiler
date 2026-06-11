# Research: sources/libabigail/tests/data/test-abicompat/test8-fn-changed-app.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-app.c`
Small C app zero-initializing `struct S` and calling `foo(struct S*)` through the v0 header. Integration role is to observe struct-pointee layout drift through a stable function name/signature. Risk: the consumer knows `sizeof(S)`, so header drift matters.
