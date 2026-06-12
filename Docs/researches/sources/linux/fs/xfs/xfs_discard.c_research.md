# Research: sources/linux/fs/xfs/xfs_discard.c

## Purpose
Implements online discard and FITRIM for XFS free space on data and realtime devices, using busy extent tracking to issue discard I/O without holding allocation locks for long periods.

## Important APIs/Data Structures
Exports `xfs_discard_extents` and `xfs_ioc_trim`, and defines global `xfs_discard_wq`. `struct xfs_trim_cur` tracks data-device free-space scan state. Realtime support defines `struct xfs_trim_rtdev`, `struct xfs_rtx_busy`, and `struct xfs_trim_rtgroup`. Busy extents are gathered into `struct xfs_busy_extents` and cleared after discard completion.

## Control Flow
Online discard walks a busy extent list, chains block discard bios, and clears busy records in workqueue completion. FITRIM copies `fstrim_range`, checks privileges/discard capability/norecovery, derives daddr ranges and minimum length, trims data AGs, then trims realtime space if present. Data trimming repeatedly forces the log, locks the AGF, scans bnobt/cntbt records in bounded batches, inserts eligible free extents as busy-discard records, drops locks, and issues async discard. Realtime trimming either uses rtgroup busy extents or synchronous rtdev discard lists depending on rtgroup support.

## Dependencies
Depends on block-layer discard APIs, XFS allocator btrees, busy extent tracking, log forcing, AG/rtgroup iteration, realtime bitmap queries, copy_to/from_user, freezer/signal checks, and tracepoints.

## Integration Points
`xfs_ioc_trim` services the FITRIM ioctl. Extent free/online discard paths call `xfs_discard_extents`. Allocation code avoids extents marked busy until discard completion clears them.

## Risks
Discard is advisory but concurrency-sensitive: extents must be marked busy while AG/rt locks protect free-space state. Long scans are batched to avoid stalls. Range conversion spans data and realtime devices and can overflow if byte/block units are mishandled.

## Test/Build Signals
Signals include FITRIM success/error codes (`-EPERM`, `-EOPNOTSUPP`, `-EROFS`, `-EINVAL`), discard tracepoints, no allocation of busy discard extents, and clean behavior with signals, freezing, realtime configs, and devices lacking discard.
