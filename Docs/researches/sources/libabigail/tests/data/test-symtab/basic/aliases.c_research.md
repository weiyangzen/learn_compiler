# Research: sources/libabigail/tests/data/test-symtab/basic/aliases.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/basic/aliases.c`
Defines one exported function and variable plus multiple strong and weak ELF aliases using GCC `alias` attributes. Important symbols are the alias names and weak variants, which exercise symbol-table alias detection for both functions and data. Risk is compiler/linker-specific alias semantics, especially for weak aliases and data symbol handling.
