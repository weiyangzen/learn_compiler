# Research: sources/libabigail/tests/data/test-read-ctf/test-linux-module.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-linux-module.c`
Purpose: Linux kernel module ABI fixture. Dependencies are `<linux/kernel.h>` and `<linux/module.h>`; important symbols are `global_sym`, `testexport`, `testexport2`, `hello_init`, `hello_exit`, and `EXPORT_SYMBOL`/`module_init`/`module_exit` macros, so the reader must cope with kernel-export conventions and `spinlock_t`.
