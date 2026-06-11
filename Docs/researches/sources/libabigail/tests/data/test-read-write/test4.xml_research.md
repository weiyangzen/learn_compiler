# Research: sources/libabigail/tests/data/test-read-write/test4.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test4.xml`
Small pointer-type fixture: `int` plus `pointer-type-def` to it. It exercises size/alignment/hash emission for pointer nodes. Useful for checking canonical pointer serialization and reader handling of referenced type IDs; risk is pointer width assumptions being implicitly 64-bit.
