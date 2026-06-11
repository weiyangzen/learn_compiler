# Research: sources/libabigail/tests/data/test-symtab/kernel-5.4/Makefile

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/kernel-5.4/Makefile`
Kernel 5.4 module build harness, structurally identical to earlier ones. It prepares a minimal kernel config with modules enabled, builds modules, and cleans intermediates. Important configuration is still the placeholder `KDIR`, which must be overridden in real use.
