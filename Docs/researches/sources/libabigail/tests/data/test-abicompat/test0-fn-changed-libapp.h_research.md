# Research: sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp.h`
Shared public header declaring opaque `S0`..`S3` and exported factory/destructor/function APIs. It is central to the test because it hides layouts from the app while exposing parameter/reference categories. Study note: `fun2` and `fun3` make symbol-removal visible even though the app does not call them.
