# Research: sources/linux/fs/gfs2/sys.h

## Purpose
`sys.h` is the small public header for GFS2 sysfs lifecycle and recovery-trigger helpers. It lets mount/unmount and recovery code register per-filesystem kobjects and expose cluster recovery control.

## Important APIs/data structures
The header forward-declares `struct gfs2_sbd` and declares `gfs2_sys_fs_add`, `gfs2_sys_fs_del`, `gfs2_sys_init`, `gfs2_sys_uninit`, and `gfs2_recover_set`.

## Control flow
Module initialization calls `gfs2_sys_init`; each mounted filesystem calls `gfs2_sys_fs_add`; unmount calls `gfs2_sys_fs_del`; module exit calls `gfs2_sys_uninit`. Recovery-related sysfs writes and cluster paths use `gfs2_recover_set` to request recovery for a journal ID.

## Dependencies
The declarations depend only on the GFS2 superblock type at header level. Implementations in `sys.c` depend on ksets, sysfs attributes, glock/recovery state, and superblock internals.

## Integration points
This header is included by superblock teardown and mount code for sysfs registration. Recovery orchestration uses `gfs2_recover_set` as the bridge from sysfs lock-module attributes into journal recovery.

## Risks
Because the API is lifecycle-oriented, missing a `gfs2_sys_fs_del` or `gfs2_sys_uninit` call leaves kobjects registered. Calling `gfs2_recover_set` before journal initialization can block on `sd_journal_ready`.

## Test/build signals
Build signals are simple prototype consistency with `sys.c`. Runtime signals include successful creation/removal of `/sys/fs/gfs2` and per-mount directories and recovery writes producing expected status updates.
