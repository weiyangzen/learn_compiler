# Research: sources/linux/mm/shrinker_debug.c

## Purpose

`shrinker_debug.c` exposes registered shrinkers through debugfs. Each shrinker gets a debugfs directory with a read-only `count` file that reports reclaimable objects by memcg and node, and a write-only `scan` file that manually triggers a shrinker scan for a selected memcg ID, NUMA node, and scan count.

## Important APIs and Data Structures

The file owns `shrinker_debugfs_ida`, used to allocate stable numeric suffixes for debugfs directory names, and `shrinker_debugfs_root`, the root `debugfs` dentry for `/sys/kernel/debug/shrinker`.

Main functions are `shrinker_debugfs_add()`, `shrinker_debugfs_rename()`, `shrinker_debugfs_detach()`, `shrinker_debugfs_remove()`, and `shrinker_debugfs_init()`. The file operations are generated for `count` through `DEFINE_SHOW_ATTRIBUTE(shrinker_debugfs_count)` and defined manually for `scan` as `shrinker_debugfs_scan_fops`.

The file references `shrinker_mutex` and `shrinker_list` from the shrinker core and uses each `struct shrinker`'s `name`, `debugfs_id`, `debugfs_entry`, flags, and callback functions.

## Control Flow

`shrinker_debugfs_init()` runs as a `late_initcall`, creates the root `shrinker` debugfs directory, then walks already registered shrinkers under `shrinker_mutex` and adds missing entries.

`shrinker_debugfs_add()` requires `shrinker_mutex`, allocates an ID from `ida`, names the directory as `<shrinker-name>-<id>`, creates the directory, stores it in the shrinker, and creates `count` and `scan` files. If debugfs is not ready yet, it returns success and lets late init add entries later.

Reading `count` calls `shrinker_debugfs_count_show()`. It allocates a per-node count array, enters RCU, iterates memory cgroups if the shrinker is memcg-aware, calls `shrinker_count_objects()` for each applicable memcg and node, and emits only rows whose total count is nonzero. Non-memcg-aware shrinkers produce only the root ID row.

Writing `scan` calls `shrinker_debugfs_scan_write()`. It copies a string from userspace, parses `<memcg-id> <nid> <nr_to_scan>`, validates the node and memcg rules, fills a `struct shrink_control`, and invokes `shrinker->scan_objects()` directly. A zero scan count is treated as a successful no-op.

Rename and removal are split to support shrinker lifetime rules. `shrinker_debugfs_rename()` allocates the new name, swaps `shrinker->name` under `shrinker_mutex`, and renames the debugfs directory. `shrinker_debugfs_detach()` clears the shrinker pointer to the debugfs entry while still under the core mutex. `shrinker_debugfs_remove()` then removes the debugfs tree and frees the ID outside the core detach step.

## Dependencies

Dependencies include debugfs, seq_file, IDA, memcg ID lookup and iteration, shrinker flags and callbacks, and core shrinker locking. It includes `internal.h` for shrinker debugfs helper declarations shared with `shrinker.c`.

## Integration Points

`shrinker.c` calls `shrinker_debugfs_add()` during registration, `shrinker_debugfs_detach()` and `shrinker_debugfs_remove()` during free, and `shrinker_debugfs_name_alloc/free()` through helper declarations outside this file. Subsystems can call the exported `shrinker_debugfs_rename()` to update a shrinker's displayed identity.

## Risks

The debugfs callbacks call shrinker methods directly, so they can perturb reclaim state and must validate user input carefully. The `count` path runs under RCU while iterating memcgs and assumes shrinker lifetime is protected by debugfs file ownership and core unregister ordering. Manual scans do not use the full deferred-accounting logic from `do_shrink_slab()`, so they are diagnostic tools rather than exact reclaim simulations. Directory rename must handle allocation and debugfs errors without leaking old names or losing the active name.

## Test and Build Signals

Build coverage requires debugfs and shrinker support, plus memcg variants. Runtime checks include presence of `/sys/kernel/debug/shrinker`, directory creation for boot-time and later shrinkers, correct `count` row format as `memcg_id node0 node1...`, rejection of invalid node IDs and nonzero memcg IDs for non-memcg-aware shrinkers, successful manual scans, rename behavior, and cleanup after shrinker unregister.
