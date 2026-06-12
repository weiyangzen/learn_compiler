# Research: sources/linux/fs/ext4/sysfs.c

## Purpose

`sysfs.c` exposes ext4 per-mount tuning, counters, error state, supported feature flags, and diagnostic procfs files. It builds generic sysfs attribute descriptors around fields in `struct ext4_sb_info`, fields in the on-disk `struct ext4_super_block`, or explicit pointers, then dispatches show/store operations by attribute ID.

## Important APIs/Data Structures

- `attr_id_t` identifies each sysfs attribute behavior, including counters, feature flags, error timestamps, pointers to integer/string/atomic fields, journal task, and special store handlers.
- `attr_ptr_t` describes where generic pointer attributes live: explicit pointer, `ext4_sb_info` offset, or `ext4_super_block` offset.
- `struct ext4_attr` wraps `struct attribute` with `attr_id`, pointer location, optional size, and either an offset or explicit pointer.
- Attribute definition macros such as `EXT4_ATTR_FUNC`, `EXT4_ATTR_OFFSET`, `EXT4_ATTR_STRING`, `EXT4_RO_ATTR_ES_UI`, and `EXT4_RW_ATTR_SBI_UI` generate `struct ext4_attr` instances.
- `ext4_attrs[]` is the per-mounted-filesystem attribute list. `ext4_feat_attrs[]` is the global supported-feature list under the ext4 feature kobject.
- `ext4_attr_show()` and `ext4_attr_store()` are the main sysfs dispatchers.
- `ext4_register_sysfs()` and `ext4_unregister_sysfs()` attach and remove per-superblock kobjects and procfs entries.
- `ext4_init_sysfs()` and `ext4_exit_sysfs()` create and destroy the global `/sys/fs/ext4` kobjects and `/proc/fs/ext4` root.

## Control Flow

Initialization starts in `ext4_init_sysfs()`: it creates the `ext4` kobject under `fs_kobj`, allocates and registers a `features` kobject, and creates `/proc/fs/ext4`. On module exit, `ext4_exit_sysfs()` puts those kobjects and removes the proc root.

When a filesystem mount is fully initialized, `ext4_register_sysfs()` initializes `sbi->s_kobj_unregister`, adds a kobject named after `sb->s_id`, and creates proc entries such as `options`, `es_shrinker_info`, `fc_info`, `mb_groups`, `mb_stats`, and `mb_structs_summary` when the proc root exists. `ext4_unregister_sysfs()` removes the proc subtree and deletes the kobject while using `s_error_notify_mutex` to coordinate with error notifications.

Reads enter `ext4_attr_show()`. Special attributes compute delayed allocation blocks, session/lifetime write kilobytes, reserved clusters, retry-limit counters, feature support strings, error timestamps, and journal task pid. Other attributes fall through to `ext4_generic_attr_show()`, which resolves a pointer with `calc_ptr()` and formats it according to `attr_id`.

Writes enter `ext4_attr_store()`. Special handlers validate and update reserved cluster count, inode readahead blocks, test error triggering, and error-report interval. Other writes use `ext4_generic_attr_store()` for unsigned int, positive-int, unsigned long, cluster count, and mballoc order fields.

Error notification enters `ext4_notify_error_sysfs()`, which signals the `errors_count` sysfs attribute if the per-superblock kobject is currently registered.

## Dependencies

This file depends on sysfs kobjects, procfs, seq/proc helpers, partition statistics, capability checks, timers, string conversion helpers, and ext4 internals from `ext4.h` and `ext4_jbd2.h`. It calls external ext4 diagnostic hooks such as `ext4_seq_options_show`, `ext4_seq_es_shrinker_info_show`, `ext4_fc_info_show`, `ext4_mb_seq_groups_ops`, `ext4_seq_mb_stats_show`, and `ext4_mb_seq_structs_summary_ops`.

Compile-time feature macros gate visible feature attributes: encryption, test dummy encryption v2, casefold, verity, encrypted casefold, blocksize greater than page size, and debug-only `simulate_fail`.

## Integration Points

- `super.c` calls `ext4_init_sysfs()` during module initialization, `ext4_exit_sysfs()` during module exit, `ext4_register_sysfs()` after mount initialization, and `ext4_unregister_sysfs()` during unmount.
- Error handling in `super.c` calls `ext4_notify_error_sysfs()` after persisted error counters change.
- The proc `options` file routes to `ext4_seq_options_show()` so mount option reporting stays shared with VFS show-options logic.
- Mballoc, fast commit, extent-status shrinker, and allocator diagnostics integrate through procfs entries created here.
- Sysfs writable attributes directly mutate `ext4_sb_info` allocator, readahead, reserved cluster, rate-limit, and error-reporting fields.

## Risks

- Generic pointer attributes are offset-based. A wrong `attr_id`, `attr_ptr`, type, or offset can read/write the wrong field or format endian on-disk fields incorrectly.
- Writable sysfs attributes mutate live filesystem tuning without broader transaction semantics. Validation in store handlers is the main guardrail.
- `trigger_fs_error` requires `CAP_SYS_ADMIN`; removing or weakening that check would provide an easy way to force filesystem error handling from unprivileged contexts.
- Error-report timer changes must safely handle enable, disable, and interval update paths; incorrect ordering can leave timers armed after teardown.
- The kobject lifetime uses completion waiting in the superblock release path. Missing `kobject_put()` or notification without `s_error_notify_mutex` can race unmount.
- Proc entries depend on other ext4 subsystems remaining initialized while the mounted filesystem exists; unregistering sysfs/procfs before journal teardown is intentional.

## Test/Build Signals

- Build coverage should include `CONFIG_EXT4_DEBUG`, `CONFIG_FS_ENCRYPTION`, `CONFIG_FS_VERITY`, `CONFIG_UNICODE`, and `CONFIG_TRANSPARENT_HUGEPAGE` variations to verify gated attributes.
- Sysfs tests should read all per-mount attributes, write valid and invalid values to writable attributes, and verify expected `-EINVAL`/`-EPERM` behavior.
- Error tests should confirm `errors_count` updates generate sysfs notifications and that `trigger_fs_error` is admin-only.
- Mount/unmount stress should watch for kobject lifetime warnings, procfs stale entries, timer use-after-free, and missing completion waits.
- Procfs diagnostics should be checked for presence under `/proc/fs/ext4/<sb-id>/` after mount and removal after unmount.
