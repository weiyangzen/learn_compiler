# Research: sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/test-headers-dir-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/test-headers-dir-v1.c`
Variant grows `opaque_struct` and `second_opaque_struct`, and includes the v1 headers where `second_public_struct` also grows. Integration role is a “weird redundant path” diff test spanning include dirs, typedefs, and function parameters. Risk: multiple related type changes can produce noisy duplicate reports if graph deduplication is weak.
