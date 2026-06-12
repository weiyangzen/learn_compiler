# Research: sources/linux/fs/nilfs2/sysfs.c

## Purpose
This file implements the NILFS2 sysfs surface under `/sys/fs/nilfs2`. It creates a global NILFS kset, a driver `features` group, one per-device kobject, per-device subgroups for checkpoints, mounted snapshots, segments, superblock state, and segment-constructor state, plus per-mounted-snapshot kobjects.

## Important APIs and Data Structures
- `nilfs_sysfs_init()` and `nilfs_sysfs_exit()` create and remove the root kset and `features` attribute group.
- `nilfs_sysfs_create_device_group()` and `nilfs_sysfs_delete_device_group()` own the per-device sysfs tree and `nilfs->ns_dev_subgroups` allocation.
- `nilfs_sysfs_create_snapshot_group()` and `nilfs_sysfs_delete_snapshot_group()` expose `struct nilfs_root` counters either as `current_checkpoint` or under `mounted_snapshots/<cno>`.
- Attribute wrappers such as `struct nilfs_dev_attr`, `struct nilfs_segments_attr`, and `struct nilfs_snapshot_attr` are declared in `sysfs.h` and map raw sysfs attributes to typed NILFS callbacks.
- Macro families `NILFS_DEV_INT_GROUP_OPS`, `NILFS_DEV_INT_GROUP_TYPE`, and `NILFS_DEV_INT_GROUP_FNS` generate common subgroup show/store/release/create/delete code.

## Control Flow
Module setup calls `nilfs_sysfs_init()`, which creates the `nilfs2` kset below `fs_kobj` and installs the `features` group. After a filesystem is loaded, `nilfs_sysfs_create_device_group()` allocates subgroup storage, creates the device kobject named from `sb->s_id`, then creates mounted-snapshot, checkpoint, segment, superblock, and segctor groups in order. Error paths unwind already-created groups in reverse order. Device deletion drops all subgroups, deletes and puts the device kobject, and frees subgroup storage.

Show callbacks read NILFS state using the relevant lock: `ns_sem` for superblock/raw superblock fields, `ns_segctor_sem` for log writer and metadata-file stats, `ns_last_segment_lock` for last-segment cursor fields, and metadata semaphores for clean segment counts. The only writable attribute here is `superblock/sb_update_frequency`, which parses an unsigned integer, clamps it to `NILFS_SB_FREQ`, and stores it under `ns_sem`.

## Dependencies
The file depends on Linux kobject/sysfs APIs, `sysfs_emit()`, `kset_create_and_add()`, `sysfs_create_group()`, and `kobject_init_and_add()`. It also depends on NILFS internals from `nilfs.h`, `mdt.h`, `sufile.h`, `cpfile.h`, and `sysfs.h`, including `struct the_nilfs`, `struct nilfs_root`, `nilfs_cpfile_get_stat()`, `nilfs_sufile_get_stat()`, `nilfs_count_free_blocks()`, and NILFS logging helpers.

## Integration Points
The NILFS mount/load path calls `nilfs_sysfs_create_device_group()` after metadata files are loaded; unload and recovery failure paths call `nilfs_sysfs_delete_device_group()`. Checkpoint root lifetime in `the_nilfs.c` calls the snapshot sysfs create/delete helpers. Userspace tools can inspect runtime state via the generated `/sys/fs/nilfs2/<device>/...` attributes, and can tune superblock update frequency through sysfs.

## Risks
The kobject ownership path is sensitive: failures must put partially initialized kobjects exactly once, and delete paths must match successful creation order. `nilfs_sysfs_delete_device_group()` deletes mounted snapshots before other groups, while creation creates `segctor` last; mismatches here would matter if dependencies change. Attribute callbacks expose live filesystem state, so missing locks or reading metadata after teardown would create races. `nilfs_dev_volume_name_show()` uses `scnprintf()` with the on-disk volume-name field size as the output size, so output is intentionally bounded but shorter than the full sysfs buffer.

## Test/Build Signals
Build coverage comes from compiling NILFS2 with sysfs support and ensuring `sysfs.c` links against the NILFS metadata helpers. Runtime signals include successful creation/removal of `/sys/fs/nilfs2/features`, per-device groups after mount, snapshot entries after snapshot mounts, readable numeric attributes, and writable `superblock/sb_update_frequency` behavior including the minimum-value clamp.
