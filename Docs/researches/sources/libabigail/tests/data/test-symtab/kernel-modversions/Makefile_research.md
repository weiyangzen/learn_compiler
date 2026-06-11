# Research: sources/libabigail/tests/data/test-symtab/kernel-modversions/Makefile

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/kernel-modversions/Makefile`
Specialized kernel-module build harness enabling `MODVERSIONS` and `CONFIG_DEBUG_INFO` in addition to `64BIT` and `MODULES`. Its purpose is to generate `.ko` files with symbol versioning metadata for libabigail tests. Biggest risk is environment/setup complexity: it requires a real kernel tree and correct config tooling, but the placeholder `KDIR` defaults to a fake path.
