# Research: sources/libabigail/tests/data/test-symtab/kernel-modversions/one_of_each.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/kernel-modversions/one_of_each.c`
Same mixed export module source as other kernel fixtures, but built under `MODVERSIONS`. The relevant distinction is not code content but the versioned symbol records the kernel build should emit. Study this alongside the Makefile because the ABI significance comes from build configuration.
