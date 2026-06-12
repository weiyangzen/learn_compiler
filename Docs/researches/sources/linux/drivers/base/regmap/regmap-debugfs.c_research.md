# Research: sources/linux/drivers/base/regmap/regmap-debugfs.c

## Purpose

This file exposes a `struct regmap` through debugfs so developers can inspect register values, access policy, cache state, and named register ranges. It is a diagnostics layer on top of core regmap operations, not a transport backend.

## Important APIs and Data Structures

- `struct regmap_debugfs_node`: temporary holder used when a regmap is created before the global debugfs root exists.
- `regmap_debugfs_init()`, `regmap_debugfs_exit()`, `regmap_debugfs_initcall()`: lifecycle hooks for creating and tearing down per-regmap debugfs trees.
- `regmap_read_debugfs()`: shared formatter for register dumps.
- `regmap_debugfs_get_dump_start()`: maps file offsets back to register numbers and maintains `map->debugfs_off_cache`.
- File operations:
  - `regmap_name_fops`
  - `regmap_map_fops`
  - `regmap_range_fops`
  - `regmap_reg_ranges_fops`
  - `regmap_cache_only_fops`
  - `regmap_cache_bypass_fops`
- External regmap/core state used directly:
  - `map->range_tree`
  - `map->cache_ops`
  - `map->cache_only`
  - `map->cache_bypass`
  - `map->cache_dirty`
  - `map->debugfs_disable`

## Control Flow

`regmap_debugfs_init()` is the entry point. If debugfs is not ready yet, the map is queued on `regmap_debugfs_early_list`. Once `regmap_debugfs_initcall()` creates `/sys/kernel/debug/regmap`, queued maps are revisited and initialized.

For a fully initialized map, the function derives a stable directory name, creates core files such as `name`, `range`, `registers`, and `access`, then adds cache control files when caching is enabled. It also walks `map->range_tree` to create per-range files and lets cache backends attach their own debugfs nodes via `cache_ops->debugfs_init`.

Reading `registers` or a named range eventually reaches `regmap_read_debugfs()`. That path computes fixed-width formatting, uses `regmap_debugfs_get_dump_start()` to convert the current file offset to a register address while skipping unreadable or precious registers, reads values through `regmap_read()`, and copies the formatted page back to userspace. `range` output is separate and prints contiguous printable register ranges derived from the same offset cache.

Writes are limited to cache control booleans unless a developer manually enables hidden compile-time blocks. Changing `cache_only` may force a `regcache_sync()` when switching back to live hardware access.

## Dependencies

- Linux debugfs, seq_file, uaccess, mutex, list, ida, and rb-tree helpers.
- Regmap core helpers from `internal.h`, especially readability, writability, precious/volatile tests, cache sync, and register reads.
- The file depends on the containing `struct regmap` exposing internal fields that are not part of a normal driver-facing abstraction.

## Integration Points

- Called by regmap core during map setup and teardown.
- Uses `regmap_read()` and `regcache_sync()` rather than bypassing the regmap core for live register access.
- Invokes cache backend hook `map->cache_ops->debugfs_init(map)` to let cache implementations extend the tree.
- Publishes per-range files based on the regmap range tree, so virtual/register-windowed maps participate naturally.

## Risks

- Debugfs reads can trigger real hardware reads from userspace, so maps with `debugfs_disable` skip setup entirely when locking is disabled.
- Cache control writes can force unexpected synchronization or bypass behavior and explicitly taint the kernel.
- The register dump offset cache mirrors printable ranges; if register access predicates change dynamically, cached layout may become stale until the map is torn down.
- Optional write support for registers and force-write-field is intentionally hidden behind source edits because it can destabilize PMICs or other sensitive devices.

## Test and Build Signals

- No dedicated unit tests live in this file.
- Hidden write paths are excluded unless the source is manually changed, which reduces normal build coverage of those branches.
- Runtime validation is mainly through debugfs behavior, lock safety, and general regmap integration exercised elsewhere, especially the KUnit coverage in `regmap-kunit.c`.
