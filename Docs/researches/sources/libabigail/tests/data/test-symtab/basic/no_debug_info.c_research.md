# Research: sources/libabigail/tests/data/test-symtab/basic/no_debug_info.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/basic/no_debug_info.c`
Single exported function source used to build `no_debug_info.so` without `-g`. It isolates behavior of pure symbol-table readers when DWARF is absent. Risk is tests unintentionally depending on debug info elsewhere and masking the purpose of this fixture.
