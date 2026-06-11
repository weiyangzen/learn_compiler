# Research: sources/libabigail/tests/data/test-read-write/test7.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test7.xml`
Tiny typedef fixture mapping `tchar` to `char`. It verifies typedef node serialization, including copied size/alignment metadata. Risk is reader canonicalization collapsing the typedef away when the test expects it to remain explicit.
