# Research: sources/libabigail/tests/data/test-symtab/kernel-5.6/Makefile

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/kernel-5.6/Makefile`
Kernel 5.6 variant of the out-of-tree module build recipe. It still relies on `tinyconfig`, enabling `64BIT` and `MODULES`, then building modules and removing intermediates. Integration role is producing version-specific `.ko` inputs for symtab tests.
