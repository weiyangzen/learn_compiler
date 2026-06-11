# Research: sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v0.c`
Baseline reserved-array fixture with `C0` ending in `char rh_kabi_reserved1[50]` and compact `C1`. Integration role is to test “allow type array” suppression/compatibility rules for inserted members consuming reserved bytes. Risk: the reserved-name convention is policy-driven rather than language-driven.
