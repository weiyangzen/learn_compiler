# Research: sources/libabigail/tests/data/test-read-dwarf/PR33090/bug1.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/PR33090/bug1.c`
Purpose: shared-library fixture with public and private-looking functions. It depends on `interface.h`, defines public `public_func1`/`public_func2`, and extra `_private_func1`; risk under test is likely symbol selection based on naming/export behavior rather than headers alone.
