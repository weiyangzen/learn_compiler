# Research: sources/libabigail/tests/data/test-abicompat/test3-fn-removed-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test3-fn-removed-v1.cc`
New versioned provider keeps `fun0@@VERSION_1.0` but moves `fun1` to `@@VERSION_2.0`. That makes the symbol name effectively incompatible for consumers expecting the default `VERSION_1.0` export. Study note: this isolates symbol-version drift from implementation drift.
