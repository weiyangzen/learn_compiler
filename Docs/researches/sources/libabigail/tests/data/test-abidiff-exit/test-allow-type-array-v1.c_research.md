# Research: sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v1.c`
Variant consumes reserved tail space correctly by inserting `int inserted` and shrinking `rh_kabi_reserved1` to 46 bytes; `C1` also gains `int m2`. Study note: `C0` is the likely “allowed” change, while `C1` provides an unrelated disallowed change to keep reports honest.
