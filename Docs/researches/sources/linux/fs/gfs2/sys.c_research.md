# Research: sources/linux/fs/gfs2/sys.c

## Purpose
`sys.c` implements GFS2 sysfs registration, per-filesystem attributes, lock-module controls, tuning knobs, recovery triggers, and uevent payloads. It gives administrators and cluster helpers a text interface to freeze, withdraw, sync statfs/quota, demote locks, set journal identity, and adjust runtime tuning.

## Important APIs/data structures
The file defines `struct gfs2_attr`, `gfs2_attr_ops`, the global `gfs2_kset`, regular attributes such as `id`, `fsname`, `uuid`, `freeze`, `withdraw`, `statfs_sync`, `quota_sync`, `quota_refresh_user`, `quota_refresh_group`, `demote_rq`, and `status`, lock-module attributes such as `proto_name`, `block`, `withdraw`, `jid`, `first`, `recover`, and tuning attributes under `tune`. Public functions are `gfs2_sys_fs_add`, `gfs2_sys_fs_del`, `gfs2_sys_init`, `gfs2_sys_uninit`, and `gfs2_recover_set`.

## Control flow
`gfs2_sys_init` creates `/sys/fs/gfs2`; `gfs2_sys_fs_add` initializes a filesystem kobject, creates default, tune, and lock-module groups, adds a `device` link, and emits an add uevent. Store handlers parse text, validate capabilities and ranges, then call freeze/thaw, withdraw, quota/statfs sync, quota refresh, lock demote, DLM block/unblock, journal recovery, or tune updates. `gfs2_sys_fs_del` reverses group/link registration and waits for kobject release.

## Dependencies
The file depends on kobject/kset sysfs APIs, VFS freeze APIs, capability checks, user namespace quota IDs, block device kobjects, GFS2 glock/recovery/quota/super utilities, and bit operations on `sd_flags` and lockstruct recovery flags.

## Integration points
Sysfs attributes connect GFS2 to userspace cluster management. The withdraw helper status attribute is consumed by the withdraw path in `util.c` after an offline uevent. Recovery attributes call into journal recovery. Tune attributes are read by quota, statfs, logging, warning, and withdraw-helper code through `gfs2_tune_get`.

## Risks
Store handlers mutate live cluster state, so permission checks and input validation are essential. `jid_store` and `lkfirst_store` must coordinate with journal ID initialization and spectator restrictions. Removing sysfs groups must match creation order to avoid leaks or dangling kobjects. The snapshot contains duplicated parsing/return lines in `quota_refresh_user_store` and `jid_store`, a signal to verify compilation and branch reachability.

## Test/build signals
Compile coverage should validate all generated attribute symbols and duplicate-code hazards. Runtime tests should mount GFS2, inspect `/sys/fs/gfs2/<table>`, exercise read-only attributes, write invalid and valid values to tune knobs, simulate recovery writes, test freeze/thaw through sysfs, and verify add/offline uevent variables.
