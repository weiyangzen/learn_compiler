# Research: sources/linux/fs/erofs/sysfs.c

## Purpose

This file exposes global and per-mounted EROFS attributes under `/sys/fs/erofs`. It registers the root kset, a `features` kobject listing supported on-disk features, and one kobject per mounted superblock for tunables such as directory readahead, synchronous decompression, cache dropping, and optional accelerator-engine selection.

## Important APIs/Data Structures

- `struct erofs_attr` wraps a sysfs `struct attribute` with an attribute id, target structure type, and byte offset into `struct erofs_sb_info` or `struct erofs_mount_opts`.
- `EROFS_ATTR_*` macros define feature attributes, read/write integer attributes, boolean attributes, and action-style attributes.
- `erofs_sb_attrs` defines per-superblock attributes, including `sync_decompress`, `drop_caches`, and `dir_ra_bytes` depending on configuration.
- `erofs_attrs` defines root-level attributes such as `accel` when ZIP acceleration is enabled.
- `erofs_feat_attrs` lists supported filesystem features such as `compr_cfgs`, `big_pcluster`, `chunked_file`, `device_table`, `sb_chksum`, `fragments`, `dedupe`, `48bit`, and `metabox`.
- `erofs_root` is the `/sys/fs/erofs` kset, and `erofs_feat` is the global feature kobject.

## Control Flow

- `erofs_init_sysfs()` names and registers the root kset under `fs_kobj`, then creates the `features` kobject with read-only feature files.
- A mounted superblock calls `erofs_register_sysfs()`, which initializes `sbi->s_kobj`, attaches it to `erofs_root`, names it from `sb->s_sysfs_name`, and waits for release completion if registration fails.
- Sysfs reads call `erofs_attr_show()`. Feature files return `supported`; pointer attributes read the configured field; accelerator reads delegate to `z_erofs_crypto_show_engines()`.
- Sysfs writes call `erofs_attr_store()`. Integer and boolean attributes parse with `kstrtoul()`, validate range, and store directly into the selected field.
- `drop_caches` accepts values 1 through 3 and can shrink compressed pclusters, invalidate managed cache pages, or do both.
- `erofs_unregister_sysfs()` removes and puts the per-superblock kobject during unmount, then waits for `erofs_sb_release()` completion.
- `erofs_exit_sysfs()` puts the feature kobject and unregisters the root kset.

## Dependencies

- Kernel sysfs/kobject APIs: `kset_register()`, `kobject_init_and_add()`, `kobject_del()`, `kobject_put()`, `sysfs_ops`, and attribute groups.
- EROFS internal state from `internal.h`, especially `struct erofs_sb_info`, `struct erofs_mount_opts`, `s_kobj`, `s_kobj_unregister`, and `dir_ra_bytes`.
- Compressed-data helpers from `compress.h`, including cache shrink and optional crypto accelerator engine show/enable/disable routines.

## Integration Points

- `super.c` calls `erofs_init_sysfs()` during module initialization, `erofs_register_sysfs()` during mount, `erofs_unregister_sysfs()` during `put_super`, and `erofs_exit_sysfs()` during module exit.
- `zdata.c` and `zutil.c` are affected by `drop_caches`, because writes can invoke `z_erofs_shrink_scan()` and `invalidate_mapping_pages(MNGD_MAPPING(sbi), ...)`.
- Userspace observability tools can probe supported features through `/sys/fs/erofs/features/*` without mounting a specific image.
- Runtime tuning of `sync_decompress` influences whether decompression queues run synchronously or in worker context.

## Risks

- Pointer-offset attributes depend on the offset and structure type matching the real field type. Adding a new attribute with the wrong type would read or write arbitrary bytes inside `erofs_sb_info`.
- `sync_decompress` has a bounded enum range; accepting out-of-range values could break decompression scheduling assumptions.
- `drop_caches` performs active cache invalidation against a mounted filesystem and must not race with unmount, which is why superblock kobject lifetime and shrinker locking matter.
- Accelerator writes disable all engines before enabling requested names; a partial failure can leave engines disabled.
- Kobject release completion is required because `sbi` owns the embedded kobject storage.

## Test/Build Signals

- Build signal: compile with and without `CONFIG_EROFS_FS_ZIP` and `CONFIG_EROFS_FS_ZIP_ACCEL` to cover conditional attributes.
- Runtime signal: `/sys/fs/erofs/features/*` files should read `supported`, and each mount should create a kobject named from `sb->s_sysfs_name`.
- Attribute tests should verify integer parsing, rejection of invalid booleans, out-of-range `sync_decompress`, invalid `drop_caches` values, and accelerator engine parse failures.
- Teardown signal: mounting and unmounting repeatedly should not leave stale per-superblock sysfs entries or wait forever on `s_kobj_unregister`.
