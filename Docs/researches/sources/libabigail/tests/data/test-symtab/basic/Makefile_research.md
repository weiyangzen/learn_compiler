# Research: sources/libabigail/tests/data/test-symtab/basic/Makefile

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/basic/Makefile`
Builds all `*.c` files into shared libraries for symbol-table tests. Key configuration: `-fPIC`, default `-g` for pattern-built `.so` files, `no_debug_info.so` intentionally omits `-g`, and most outputs link against `link_against_me.so` to seed undefined/imported symbols. Integration role is generating controlled ELF test inputs; risks are GNU make wildcard dependence, non-portable `rm $(libs)`, and runtime linker behavior if `link_against_me.so` is not found during inspection.
