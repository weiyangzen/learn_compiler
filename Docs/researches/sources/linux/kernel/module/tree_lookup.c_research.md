# Research: sources/linux/kernel/module/tree_lookup.c

## Purpose
This file implements fast RCU-safe module address lookup using a latched red-black tree. It accelerates `__module_address()` for tracing, perf, CFI, and stack-unwinding-heavy paths.

## Important APIs/Data Structures
Important APIs are `mod_tree_insert()`, `mod_tree_remove_init()`, `mod_tree_remove()`, and `mod_find()`. Data structures include `struct mod_tree_root`, `struct mod_tree_node`, `struct module_memory`, `struct latch_tree_node`, and `struct latch_tree_ops`.

## Control Flow
Each non-empty module memory region is inserted into the latch tree when a module is added. Init memory regions are removed after successful module init when init memory is freed. All regions are removed on module unload or failed load cleanup. `mod_find()` performs a latch-tree lookup by address and returns the owning module pointer stored in the containing `mod_tree_node`.

## Dependencies
The file depends on `linux/rbtree_latch.h`, module memory ranges, RCU-safe latch tree lookup semantics, and serialization of tree modifications by `module_mutex`.

## Integration Points
`main.c` calls insertion/removal helpers while maintaining the global module list and memory bounds. `__module_address()` first checks coarse bounds in `mod_tree`, then uses `mod_find()` when `CONFIG_MODULES_TREE_LOOKUP` is enabled.

## Risks
All inserted ranges must be removed before memory is freed, especially init regions after module init. Bounds in `main.c` and tree contents must stay consistent. Overlapping or zero-sized ranges would break lookup assumptions, so insertion skips empty memory.

## Test/Build Signals
Build inclusion requires `CONFIG_MODULES_TREE_LOOKUP`, which is selected for perf, tracing, or CFI needs. Runtime signals include correct module attribution for addresses in stack traces and no stale module lookups after init memory free or unload.
