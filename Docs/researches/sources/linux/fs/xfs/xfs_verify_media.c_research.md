# Research: sources/linux/fs/xfs/xfs_verify_media.c

## Purpose
This file implements the XFS media verification ioctl. It reads user-selected device ranges to force media/protection checks, advances the verified start offset, reports significant media failures to health monitoring, and, when reverse mapping is available, reports affected file data ranges.

## Important APIs/data structures
The public entry point is `xfs_ioc_verify_media`. Internal helpers include `xfs_verify_media`, `xfs_verify_media_error`, `xfs_verify_iosize`, `xfs_verify_alloc_folio`, `xfs_verify_report_losses`, and `xfs_verify_report_data_lost`. The ioctl payload is `struct xfs_verify_media`; internal loss reporting uses `struct xfs_group_data_lost` and rmap records.

## Control flow
The ioctl validates `CAP_SYS_ADMIN`, copies and checks the user structure, selects data/log/realtime buftarg, clamps the end address to the device, checks sector alignment, and loops over synchronous read bios backed by a reusable folio. On read failure, it records an initial I/O error if no progress was made, optionally reports health events, and walks reverse mappings for data or realtime groups to notify affected inodes.

## Dependencies
The implementation depends on block bios, folios, XFS buftargs, rmap btrees, AG/RT group iteration, transaction allocation, inode lookup, healthmon, fserror reporting, tracepoints, and XFS device identifiers.

## Integration points
The file plugs into ioctl handling through `xfs_ioc_verify_media` declared in `xfs_verify_media.h`. It integrates with rmap metadata to translate bad physical ranges into inode/file offsets and with health monitoring to report media events.

## Risks
Incorrect range conversion between daddr, fsblock, realtime block, and group block units can over-report or under-report data loss. Error handling intentionally ignores rmap lookup failures in per-record reporting, which avoids ioctl failure but can hide incomplete notifications. Long scans need signal and rest throttling to avoid poor responsiveness.

## Test/build signals
Test signals include ioctl validation, unaligned range rejection, progress updates across partial scans, injected `BLK_STS_MEDIUM`/`BLK_STS_PROTECTION` failures, data and realtime rmap reporting, no-rmap filesystems, and signal interruption during long verification.
