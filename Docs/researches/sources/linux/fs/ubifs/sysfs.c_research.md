# Research: sources/linux/fs/ubifs/sysfs.c

## Purpose
`sysfs.c` exposes per-mounted-UBIFS error counters under the global UBIFS sysfs kset. It provides read-only attributes for magic, node, and CRC errors, and manages per-mount kobject lifetime.

## Important APIs and Data Structures
- `enum attr_id_t` identifies supported attributes: `errors_magic`, `errors_node`, and `errors_crc`.
- `struct ubifs_attr` wraps `struct attribute` with an attribute ID.
- `ubifs_attr_show()` maps a sysfs read to fields in `c->stats`.
- `ubifs_sysfs_register(struct ubifs_info *c)` allocates `struct ubifs_stats_info`, creates the per-filesystem kobject, and names it from UBI device and volume IDs.
- `ubifs_sysfs_unregister(struct ubifs_info *c)` removes the kobject, waits for release, and frees stats.
- `ubifs_sysfs_init()` registers the global `ubifs` kset under `fs_kobj`.
- `ubifs_sysfs_exit()` unregisters the global kset.

## Control Flow
Module initialization calls `ubifs_sysfs_init()`, which names and registers `ubifs_kset`.

On mount, `ubifs_sysfs_register()` allocates `c->stats`, formats the directory name with `UBIFS_DFS_DIR_NAME`, initializes completion state, and calls `kobject_init_and_add()` using `ubifs_sb_ktype`. On failure after kobject initialization, it calls `kobject_put()` and waits for `ubifs_sb_release()` to complete before freeing stats.

Sysfs reads call `ubifs_attr_show()`, recover `struct ubifs_info` with `container_of(kobj, struct ubifs_info, kobj)`, recover the attribute wrapper, and emit the selected counter.

Unmount calls `ubifs_sysfs_unregister()`, which deletes and puts the kobject, waits for release completion, and frees the stats block.

## Dependencies
This file depends on `struct ubifs_info` containing `kobj`, `kobj_unregister`, `stats`, and volume info fields; `struct ubifs_stats_info` containing error counters; sysfs/kobject/kset kernel APIs; `fs_kobj`; and UBIFS naming constants.

## Integration Points
`super.c` calls `ubifs_sysfs_init()` during module init, `ubifs_sysfs_exit()` during module exit, `ubifs_sysfs_register()` during mount, and `ubifs_sysfs_unregister()` during mount failure or unmount. Other UBIFS I/O and validation paths increment the counters exposed here.

The per-mount sysfs directory name should match the superblock sysfs name pattern set in `super.c` so users can correlate VFS and UBIFS-specific data.

## Risks
- Kobject lifetime is sensitive: freeing `c->stats` before kobject release would allow use-after-free from sysfs reads.
- Directory-name truncation is explicitly rejected; changing `UBIFS_DFS_DIR_LEN` or `UBIFS_DFS_DIR_NAME` must preserve enough room.
- Attribute show assumes `c->stats` is valid for the life of the kobject.
- The attributes are read-only counters. Adding writable attributes would require synchronization and validation not present here.

## Test and Build Signals
- Build coverage requires sysfs/kobject APIs and UBIFS compilation.
- Mount/unmount tests should verify `/sys/fs/ubifs/<ubi_vol>/errors_magic`, `errors_node`, and `errors_crc` appear and disappear cleanly.
- Fault tests should increment each counter through corrupted-node scenarios and verify sysfs output changes.
- Kobject lifetime tests should stress repeated mount/unmount while reading attributes.
