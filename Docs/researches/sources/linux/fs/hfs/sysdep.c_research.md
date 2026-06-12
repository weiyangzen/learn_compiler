# Research: sources/linux/fs/hfs/sysdep.c

## Purpose
Provides HFS dentry operations and timezone revalidation behavior for cached dentries.

## Important APIs/Data Structures
Defines `hfs_revalidate_dentry()` and exports `hfs_dentry_operations` with `.d_revalidate`, `.d_hash`, and `.d_compare`. It uses `struct hfs_inode_info::tz_secondswest` to track the timezone offset used when inode times were loaded.

## Control Flow
Revalidation rejects RCU lookup, accepts negative dentries, and for positive dentries computes the difference between current `sys_tz` and the inode's stored timezone offset. When the timezone changed, it adjusts ctime, atime, and mtime by that delta and records the new offset.

## Dependencies
Uses Linux namei/dentry APIs, HFS inode private state, and string helpers from `string.c`.

## Integration Points
Installed with `set_default_d_op()` during mount in `super.c`. Hash and compare operations feed HFS case-insensitive dcache behavior; revalidation keeps displayed times consistent with HFS local-time semantics.

## Risks
Timezone mutation during dentry revalidation changes inode timestamps outside normal writeback paths. RCU lookup fallback may reduce lookup fast-path efficiency. Correctness depends on `HFS_I(inode)->tz_secondswest` being initialized for all HFS inodes.

## Test/Build Signals
Signals include case-insensitive lookup, dcache behavior after timezone changes, and no RCU-mode revalidation misuse. String behavior is covered by KUnit, but timezone adjustment is not.
