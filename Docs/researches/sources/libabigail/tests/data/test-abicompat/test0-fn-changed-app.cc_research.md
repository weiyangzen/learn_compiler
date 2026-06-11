# Research: sources/libabigail/tests/data/test-abicompat/test0-fn-changed-app.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-app.cc`
C++ consumer for the `libapp` fixture: it allocates `S0`/`S1`, calls `fun0`/`fun1`, then destroys the objects. Important symbols are the imported factory/destructor functions and opaque forward-declared structs from the header. Risk: the app only sees incomplete types, so compatibility hinges on function contracts and pointee/reference layout assumptions in the provider.
