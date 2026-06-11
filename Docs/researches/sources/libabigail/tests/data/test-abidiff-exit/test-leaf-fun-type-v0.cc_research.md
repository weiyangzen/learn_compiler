# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-fun-type-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-fun-type-v0.cc`
Baseline leaf-report fixture where `struct ops` owns callback `void (*munge)(int)`. It is intentionally tiny so the changed function type is the only interesting leaf in v1. Study note: `register_ops` forces the struct into the ABI.
