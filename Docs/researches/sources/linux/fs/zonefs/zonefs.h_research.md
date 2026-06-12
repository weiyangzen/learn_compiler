# Research: sources/linux/fs/zonefs/zonefs.h

## Purpose
This header defines shared zonefs constants, in-memory and on-disk structures, feature and mount-option flags, inline helpers, logging macros, and cross-file function declarations.

## Important APIs and Data Structures
- `enum zonefs_ztype` distinguishes conventional and sequential zone file groups.
- `struct zonefs_zone` stores per-file zone flags, sector, size, capacity, write pointer offset, mode, uid, and gid.
- `struct zonefs_zone_group` stores group inode, zone count, and zone descriptor array.
- `struct zonefs_inode_info` embeds the VFS inode and adds truncate/write-open serialization state.
- `struct zonefs_super` defines the 4096-byte on-disk superblock with magic, CRC, label, UUID, features, uid, gid, permissions, and reserved bytes.
- `struct zonefs_sb_info` stores mount options, features, groups, block accounting, sequential-zone limits/counters, sysfs state, and kobject fields.

## Control Flow
Inline helpers classify zones and inodes as conventional or sequential, extract zonefs inode and superblock private structures, and wrap I/O error recovery with `i_truncate_mutex`. Function declarations connect super, file, and sysfs implementation files.

## Dependencies
The header depends on Linux VFS, magic numbers, UUID, mutex/rwsem, kobject, block zone types, and zonefs build configuration. It is the central include for all zonefs implementation files.

## Integration Points
`super.c`, `file.c`, `sysfs.c`, and `trace.h` all include this header. On-disk format tooling must match `struct zonefs_super` and feature flag definitions. VFS integration uses exported file, directory, address-space, and sysfs declarations.

## Risks
On-disk structure layout is ABI-sensitive and must remain exactly `ZONEFS_SUPER_SIZE`. Mount-option constants include user-visible policy, so changes can alter error recovery semantics. `zonefs_io_error` takes `i_truncate_mutex`; callers already holding it must use `__zonefs_io_error` directly to avoid deadlock.

## Test and Build Signals
Build signals include `BUILD_BUG_ON(sizeof(struct zonefs_super) != ZONEFS_SUPER_SIZE)` in `super.c`, successful cross-file prototype checks, and trace compilation. Runtime tests should cover feature flags, mount options, inode private data, sysfs counters, and I/O error helper locking.
