# Research: sources/libabigail/tests/data/test-abicompat/test1-fn-removed-app.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test1-fn-removed-app.cc`
Minimal consumer importing `fun1` and `fun2` and invoking both. Its only purpose is to force an executable dependency on functions later removed from the provider. Risk/study point: there is no header indirection, so compatibility analysis is purely symbol-based.
