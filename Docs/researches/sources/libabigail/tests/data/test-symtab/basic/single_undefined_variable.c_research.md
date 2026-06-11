# Research: sources/libabigail/tests/data/test-symtab/basic/single_undefined_variable.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/basic/single_undefined_variable.c`
Declares one external variable and reads it via static helpers. It mirrors the previous fixture for data symbols, ensuring imported variables appear in symtab results while local helpers do not. Risk is optimization potentially removing dead code in other build modes, though the test Makefile uses default non-optimizing behavior.
