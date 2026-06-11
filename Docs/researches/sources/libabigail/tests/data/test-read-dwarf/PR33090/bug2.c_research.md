# Research: sources/libabigail/tests/data/test-read-dwarf/PR33090/bug2.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-dwarf/PR33090/bug2.c`
Purpose: companion library to `bug1.c`. It keeps the same public functions from `interface.h` but swaps in `_private_func2`, allowing comparisons where the nominal public ABI stays fixed while internal extra symbols differ.
