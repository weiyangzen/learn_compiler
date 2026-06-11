# Research: sources/libabigail/tests/data/test-read-write/test9.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test9.xml`
Function declaration fixture inside namespace `inner`. It defines `func` with mangled name `some-mangling`, marked `declared-inline='yes'`, taking `char` and `int*`, and returning `int`. Integration role is targeted validation of function signatures plus inline/linkage metadata; risk is parameter ordering or inline flags being dropped during round-trip.
