# Research: sources/libabigail/tests/data/test-abicompat/test9-fn-changed-app.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-app.cc`
C++ app constructing `S` and calling `foo(S&)` using the v0 header. It is the reference-parameter counterpart to test8’s pointer case. Risk: references preserve the exact object ABI expectations of the caller.
