# Research: sources/llvm-project/clang/test/CodeGen/attribute-section-data-common.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attribute-section-data-common.c`
Purpose: simple compile-only test ensuring a data declaration may use the Mach-O section string `"__DATA, __common"`. The symbol is `rtxc_log_A`. Integration is section attribute acceptance for data objects; there are no IR checks, so it mainly guards against rejection/crash.
