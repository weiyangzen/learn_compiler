# Research: sources/libabigail/tests/data/test-diff-filter/test5-2-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test5-2-v1.cc`
Variant uses `struct C0`, keeps `m0`, changes `vfn2` return type to `int`, and returns typedef `c0_type`. Risk: vtable slot type changes are ABI-significant, unlike mere typedef spelling.
