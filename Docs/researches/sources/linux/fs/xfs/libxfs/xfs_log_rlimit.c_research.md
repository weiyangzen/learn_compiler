# Research: sources/linux/fs/xfs/libxfs/xfs_log_rlimit.c

## Purpose
Computes the maximum transaction reservation relevant to minimum log sizing and calculates the minimum valid log size for a filesystem configuration.

## Important APIs and Data Structures
Exports `xfs_log_get_max_trans_res` and `xfs_log_calc_minimum_size`. Important helpers are `xfs_want_minlogsize_fixes`, `xfs_log_calc_max_attrsetm_res`, and `xfs_log_calc_trans_resv_for_minlogblocks`. Uses `struct xfs_mount`, `struct xfs_sb`, `struct xfs_trans_resv`, and `struct xfs_trans_res`.

## Control Flow
The code first decides whether newer minimum-log-size fixes can apply by checking v5 superblock and parent-pointer incompat feature bits. It computes a maximum attr set reservation, computes a special reservation table for minimum-log calculations, scans all transaction reservations for the largest log space requirement, and overrides with the attr calculation if larger. Minimum log size then converts the maximum reservation to log units, accounts for log stripe unit padding, multiplies by `XFS_MIN_LOG_FACTOR`, and returns filesystem blocks.

## Dependencies
Depends on transaction reservation calculation helpers, attr geometry, directory/attr space reservation macros, bmap btree reservation helpers, log version and stripe-unit fields, tracepoints, and feature predicates for rmapbt, reflink, parent pointers, and log v2.

## Integration Points
Used by mkfs-style setup and mount-time validation to decide whether the log is large enough. It coordinates with `xfs_trans_resv_calc` and reservation macros used by actual transaction code, while preserving older oversized calculations for compatibility with older kernels.

## Risks
Minimum log size is a compatibility boundary: reducing it for old feature sets can produce filesystems that older kernels reject. Temporarily modifying `mp->m_rmap_maxlevels` must be restored. Unit conversions between bytes, filesystem blocks, basic blocks, and stripe units are easy to get wrong and can under-reserve the log.

## Test and Build Signals
Build coverage requires transaction reservation and attr/bmap reservation helpers. Runtime or mkfs signals include correct minimum log sizes for plain, rmapbt, reflink, parent-pointer, and striped-log configurations, plus mount rejection of undersized logs.
