# Research: sources/linux/fs/xfs/xfs_fsmap.c

## Purpose
This file implements the XFS `GETFSMAP` ioctl backend. It translates userspace fsmap keys into XFS internal keys, queries data/log/realtime devices through rmap btrees, free-space btrees, or realtime bitmaps, synthesizes gaps, marks shared mappings, and copies results back to userspace in bounded batches.

## Important APIs and Data Structures
- `xfs_ioc_getfsmap` is the ioctl entry point.
- `struct xfs_getfsmap_info` tracks query state, output buffer, AGF buffer, current group, low/high rmap keys, next expected disk address, gap owner, and device id.
- `struct xfs_getfsmap_dev` maps a device id to a query handler and sector count.
- `struct xfs_fsmap`, `struct xfs_fsmap_head`, and `struct xfs_fsmap_irec` are internal representations from the header.
- Query helpers target data rmapbt, data bnobt, external log, realtime bitmap, and realtime rmapbt.

## Control Flow
The ioctl copies and validates the userspace header, allocates a temporary output buffer up to 128 KiB with a page fallback, converts keys to internal units, and repeatedly calls `xfs_getfsmap` until no more records or the userspace buffer is full. Each iteration copies records out, updates the low key to the last record, and sets `FMR_OF_LAST` on the final record.

`xfs_getfsmap` validates flags, devices, and key ordering, chooses rmap-backed queries only for rmapbt filesystems and privileged callers, builds device handlers, sorts them by device id, and processes each device in range under an empty transaction. Data-device helpers convert fs-wide sector keys into per-AG rmap or bnobt keys, iterate AGs, read AGF buffers, query btrees, and synthesize final gaps. Realtime helpers do analogous rtgroup/rtrmap/rtbitmap scans. Formatting helpers convert owners, flags, offsets, lengths, and shared-state checks into userspace records.

## Dependencies
The file depends on Linux fsmap ABI, XFS btree/rmap/refcount/alloc APIs, realtime bitmap and realtime rmap/refcount btrees, transaction buffer locking, group iteration, capability checks, device encoding, tracepoints, and copy_to/from_user.

## Integration Points
`xfs_ioc_getfsmap` is called by ioctl dispatch. Rmapbt/refcountbt integration determines precise ownership and shared flags. Without admin capability or rmapbt support, the data-device path can fall back to free-space btree reporting, which has less owner detail.

## Risks
Continuation keys are complex because shared file data can have multiple records for the same physical blocks; non-shareable records advance physical position while shareable records advance owner offset. Gap synthesis depends on `next_daddr`, low/high daddr handling, and device boundaries. Privilege gating changes result detail. Realtime zoned/internal layouts require synthetic device handling.

## Test and Build Signals
Tests should cover counting mode, small output buffers, continuation from last record, device-range filtering, invalid keys, rmapbt vs bnobt behavior, shared reflink detection, external log reporting, realtime bitmap reporting, realtime rmapbt reporting, and zoned internal realtime ranges. The visible source contains duplicated braces/tokens in `xfs_getfsmap_frec_before_start`, duplicated cursor initialization text, and a duplicated `return error`, which are build signals.
