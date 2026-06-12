# Research: sources/linux/fs/gfs2/util.h

## Purpose
`util.h` defines GFS2 logging, assertion, consistency, metadata validation, I/O error, tune access, and withdraw helper interfaces. It wraps source-location-aware reporting macros around implementation functions in `util.c`.

## Important APIs/data structures
Macros include `fs_emerg`, `fs_warn`, `fs_err`, `fs_info`, `gfs2_assert`, `gfs2_assert_withdraw`, `gfs2_assert_warn`, `gfs2_consist`, `gfs2_consist_inode`, `gfs2_consist_rgrpd`, `gfs2_metatype_check`, `gfs2_io_error`, and `gfs2_io_error_bh`. Inline helpers include `gfs2_meta_check`, `gfs2_metatype_check_i`, `gfs2_metatype_set`, `gfs2_tune_get_i`, and `gfs2_withdrawn`. It declares global slab caches, `gfs2_page_pool`, `gfs2_control_wq`, journal cleanliness checks, freeze helpers, `gfs2_lm`, `gfs2_withdraw_func`, and `gfs2_withdraw`.

## Control flow
Callers use inline metadata checks after reading buffers; bad magic or type calls into reporting helpers and typically withdraws. Assertion macros test a condition and call warning or withdraw variants with function/file/line context. Tune reads take `gt_spin`, copy a field, and release the lock. `gfs2_withdrawn` checks `SDF_WITHDRAWN` on the superblock flags.

## Dependencies
The header depends on GFS2 superblock, inode, rgrp, tune, and on-disk metadata header structures, plus kernel logging, buffer-head, mempool, and workqueue declarations.

## Integration points
This header is widely included across GFS2 and standardizes how source files report fatal metadata problems. `gfs2_metatype_set` is used when creating new metadata blocks, and the cache globals are used by allocation code throughout the filesystem.

## Risks
Because macros can withdraw or panic, they must only guard real consistency failures. `gfs2_metatype_check_i` treats a bad magic separately from a wrong type; callers relying on the returned nonzero value must not continue using invalid metadata. `gfs2_tune_get` reads lock-protected fields but does not validate semantic ranges; sysfs writers must enforce those.

## Test/build signals
Build signals include macro expansion correctness across many callers. Runtime signals include expected withdraw behavior for injected bad metadata, rate-limited warnings from `gfs2_assert_warn`, and correct tune values observed after sysfs updates.
