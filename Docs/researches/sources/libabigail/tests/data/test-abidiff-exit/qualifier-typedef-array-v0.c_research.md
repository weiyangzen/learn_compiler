# Research: sources/libabigail/tests/data/test-abidiff-exit/qualifier-typedef-array-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/qualifier-typedef-array-v0.c`
Baseline qualifier-normalization fixture layering typedefs `A`..`H` over `void *[7]`, then embedding them in `struct S`. It probes how qualifiers propagate through array typedef chains. Risk/study point: `restrict` and array-qualified typedef semantics are subtle and compiler-sensitive.
