# Research: sources/libabigail/tests/data/test-symtab/kernel-4.14/Makefile

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/kernel-4.14/Makefile`
Kernel-module build harness targeting Linux 4.14-style fixtures. It uses placeholder `KDIR`, runs `tinyconfig`, enables `64BIT` and `MODULES`, builds the kernel tree, then builds out-of-tree modules and deletes intermediates. Integration role is generating `.ko` files whose exported symbols can be parsed by libabigail; main risks are strong environment dependence and the non-portable use of `pushd/popd`.
