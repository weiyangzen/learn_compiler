# Research: sources/libabigail/tests/data/test-symtab/kernel-4.14/one_of_each.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/one_of_each.c`
Kernel module exporting one normal function, one GPL-only function, one normal variable, and one GPL-only variable via `EXPORT_SYMBOL`/`EXPORT_SYMBOL_GPL`. It also defines local non-exported symbols to ensure export filtering works. This is the main mixed-case fixture for module symbol class and license-tag handling.
