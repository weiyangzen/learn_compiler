# Research: sources/libabigail/tests/data/test-abicompat/test3-fn-removed-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test3-fn-removed-v0.cc`
Baseline provider using inline `asm(".symver ...")` to map internal implementations to exported versioned symbols `fun0@@VERSION_1.0` and `fun1@@VERSION_1.0`, plus extra `fun3`. This is a symbol-versioning fixture rather than a type-layout fixture. Risk/study point: version-script behavior and `.symver` syntax are toolchain-sensitive.
