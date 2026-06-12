# Research: sources/linux/mm/shmem_quota.c

## Purpose

`shmem_quota.c` supplies an in-memory quota format for tmpfs and other filesystems without persistent quota storage. Conventional quota implementations can evict unused dquots and reload their limits from disk. This implementation cannot do that because all authoritative quota limits live in memory, so it keeps a persistent per-quota-type red-black tree of quota IDs and limits in `mem_dqinfo->dqi_priv`.

## Important APIs and Data Structures

The central local structure is `struct quota_id`, an rb-tree node containing a numeric `id` and block/inode hard and soft limits. The rb-tree root is allocated per quota type by `shmem_read_file_info()` and freed by `shmem_free_file_info()`.

The quota format is exported through `struct quota_format_type shmem_quota_format`, with `qf_fmt_id = QFMT_SHMEM` and `shmem_format_ops`. The dquot integration surface is `const struct dquot_operations shmem_quota_operations`, which provides `acquire_dquot`, `release_dquot`, `alloc_dquot`, `destroy_dquot`, `write_info`, `mark_dirty`, and `get_next_id`.

Constants `SHMEM_MAX_IQ_TIME` and `SHMEM_MAX_DQ_TIME` set inode and data soft-limit grace periods to one week. Limits are capped through `SHMEM_QUOTA_MAX_SPC_LIMIT` and `SHMEM_QUOTA_MAX_INO_LIMIT` from the shmem quota definitions.

## Control Flow

Quota activation asks `shmem_check_quota_file()` whether a quota file exists; this returns success because no file is needed. `shmem_read_file_info()` allocates an empty rb-root, sets maximum limits and grace times, and attaches it to `dqi_priv`. `shmem_write_file_info()` and `shmem_dquot_write_info()` are no-ops because there is no backing store.

`shmem_acquire_dquot()` is called when a dquot is brought active. It locks `dq_lock`, takes `dqio_sem` for writing, searches the rb-tree for the dquot ID, and creates a new `quota_id` entry if none exists. New entries inherit default user or group hard limits from `struct shmem_sb_info::qlimits`. The stored limits are copied into `dquot->dq_dqb`, `DQ_FAKE_B` is set if all limits are zero, and `DQ_ACTIVE_B` is published after a memory barrier.

`shmem_release_dquot()` stores modified limits back into the tree or removes the tree entry if `shmem_is_empty_dquot()` says the dquot contains no useful state. It avoids releasing a dquot that is still busy and warns if the rb-tree entry cannot be found. `shmem_get_next_id()` iterates the sorted rb-tree to return the next active quota ID for quota listing.

## Dependencies

The file depends on core quota infrastructure (`quotaops.h`, `quota.h`), superblock quota state (`sb_dqopt()`, `sb_dqinfo()`, `sb_has_quota_active()`), Linux rb-trees, dquot locking, and tmpfs superblock state from `linux/shmem_fs.h`. It uses `GFP_NOFS` allocations to avoid filesystem reclaim recursion while quota operations are active.

## Integration Points

`shmem.c` installs `shmem_quota_operations` into `sb->dq_op`, assigns `dquot_quotactl_sysfile_ops` to `s_qcop`, registers `QFMT_SHMEM`, and enables quota tracking on tmpfs mounts with quota options. Quota allocation/free hooks are then reached indirectly from shmem inode and block accounting through `dquot_alloc_inode()`, `dquot_free_inode()`, `dquot_alloc_block_nodirty()`, `dquot_free_block_nodirty()`, and ownership transfer paths.

## Risks

The major risk is losing limits if a dquot is treated as discardable when it still carries user-provided state. That is why fake or empty dquots are explicitly detected before removal. Lock ordering is also important: operations use `dquot->dq_lock`, `dqio_sem`, and `dq_dqb_lock`, and changing that order could deadlock quota users. The `shmem_is_empty_dquot()` local variables are assigned only for user and group quota types; callers are expected to use supported tmpfs quota types only. Allocation failure while acquiring a new ID returns `-ENOMEM` and prevents quota state from being initialized.

## Test and Build Signals

Build coverage requires `CONFIG_TMPFS_QUOTA` and the quota subsystem. Runtime tests should mount tmpfs with `quota`, `usrquota`, or `grpquota`; set global block and inode hard limits; allocate files and inodes until limits are hit; remount and verify unsupported limit changes are rejected by shmem; enumerate quota IDs; and verify limits are retained while dquots are released and reacquired. Error-path testing should include memory pressure during `kzalloc_obj()` and quota disable to ensure rb-tree entries and roots are freed.
