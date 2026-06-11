# Research: sources/libabigail/tests/data/test-diff-suppr/test39-opaque-type-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test39-opaque-type-v1.c`
Variant grows `_StructType` with `char m1`, adds `_AnotherStructType`, keeps `foo(StructType*)`, and changes `bar` to take `AnotherStructType*`. Risk: mixes suppressible opaque-struct growth with explicit public signature change.
