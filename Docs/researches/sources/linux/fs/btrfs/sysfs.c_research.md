# Research: sources/linux/fs/btrfs/sysfs.c

## Purpose
This file implements the Btrfs sysfs surface under `/sys/fs/btrfs`. It exposes global feature support, per-filesystem attributes, per-device state, allocation and RAID profile accounting, discard tunables, read-policy controls, and qgroup statistics. It also owns the kobject lifecycle for fsid, device, allocation, discard, debug, and qgroup directories.

## Important APIs/data structures
Core exported APIs include `btrfs_init_sysfs()`, `btrfs_exit_sysfs()`, `btrfs_sysfs_add_fsid()`, `btrfs_sysfs_remove_fsid()`, `btrfs_sysfs_add_mounted()`, `btrfs_sysfs_remove_mounted()`, `btrfs_sysfs_add_device()`, `btrfs_sysfs_remove_device()`, `btrfs_sysfs_add_space_info_type()`, `btrfs_sysfs_remove_space_info()`, `btrfs_sysfs_add_block_group_type()`, `btrfs_sysfs_feature_update()`, and qgroup add/delete helpers. Important internal types are `struct btrfs_feature_attr`, which binds a sysfs attribute to a feature set and bit, and `struct raid_kobject`, which represents per-RAID-profile allocation directories.

The attribute macro family (`BTRFS_ATTR`, `BTRFS_ATTR_RW`, `BTRFS_ATTR_W`, `BTRFS_FEAT_ATTR_*`) standardizes kobj attribute declaration. Global arrays such as `btrfs_supported_feature_attrs`, `btrfs_supported_static_feature_attrs`, `btrfs_attrs`, `devid_attrs`, `space_info_attrs`, `raid_attrs`, `discard_attrs`, `qgroups_attrs`, and `qgroup_attrs` define the exposed file sets.

## Control flow
Module initialization creates the top-level `btrfs` kset, initializes feature-name tables, creates `/sys/fs/btrfs/features`, and optionally creates debug groups. Filesystem discovery uses `btrfs_sysfs_add_fsid()` to create the UUID directory plus `devices` and `devinfo`. Mount-time setup calls `btrfs_sysfs_add_mounted()`, which adds device entries, per-fs files, feature group, discard directory, unknown-feature attributes, `bdi` link, and allocation directory.

Show/store handlers read or mutate kernel state directly. Feature stores validate mounted read-write state and safe-set/safe-clear masks, then update the superblock copy under `super_lock` and wake the transaction thread for commit. Discard stores update `discard_ctl` rate limits and scheduling. Allocation stores validate capability and size constraints before changing chunk-size or reclaim parameters. Device stores update scrub limits. Qgroup stores update qgroup drop-subtree threshold under `qgroup_lock`.

Removal unwinds in reverse: mounted state removes links, files, discard/allocation/debug kobjects, unknown feature attrs, and device entries; fsid removal deletes device directories and waits for kobject release completions.

## Dependencies
The file depends on the kernel kobject/sysfs APIs, capability checks, atomic and spinlock primitives, Btrfs superblock accessors, device management, transaction scheduling, discard control, block group and space info structures, qgroup state, and read policy definitions. Conditional behavior is compiled under `CONFIG_BTRFS_DEBUG`, `CONFIG_BTRFS_EXPERIMENTAL`, `CONFIG_BLK_DEV_ZONED`, and `CONFIG_FS_VERITY`.

## Integration points
This is the integration layer between mounted Btrfs state and userspace observability/control. It is called from mount/unmount paths, device discovery and replacement flows, block group allocation, qgroup initialization, feature changes, and module init/exit. The read-policy parser is shared through `btrfs_read_policy_to_enum()` and experimental module parameter initialization.

## Risks
Sysfs handlers run in contexts where sleeping allocation and transaction side effects can be dangerous; the file uses NOFS around selected kobject additions and avoids full commits from sysfs stores. Feature modification must preserve compatibility guarantees through safe masks. Kobject cleanup ordering is fragile because device, fsid, and qgroup objects use embedded kobjects and completion-based release. Attribute visibility for unknown and unsupported feature bits can expose misleading state if feature masks or initialization tables drift.

## Test/build signals
Build coverage depends on Btrfs and the relevant config options. Runtime signals are sysfs file creation/removal, successful mount/unmount without kobject warnings, valid reads from `/sys/fs/btrfs/features` and `/sys/fs/btrfs/<uuid>`, and correct permission/error returns for stores such as feature toggles, label writes, read policy, discard limits, chunk size, and qgroup thresholds. No local selftest entry in this file directly exercises sysfs.
