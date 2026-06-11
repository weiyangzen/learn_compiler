# Research: sources/libabigail/tests/data/test-symtab/kernel/Makefile

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/kernel/Makefile`
Generic kernel-module build recipe, effectively the non-versioned baseline outside the explicit 4.14/4.19/5.4/5.6 directories. It configures and builds an out-of-tree module set with exported symbol fixtures. Risks mirror the other kernel Makefiles: placeholder `KDIR`, dependence on kernel scripts, and shell builtins like `pushd`.
