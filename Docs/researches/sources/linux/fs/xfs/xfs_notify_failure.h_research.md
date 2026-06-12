# Research: sources/linux/fs/xfs/xfs_notify_failure.h

## Purpose
`xfs_notify_failure.h` exposes XFS DAX holder operations so the DAX subsystem can notify XFS about media failures or device pre-removal events.

## Important APIs/Data Structures
The sole exported symbol is `xfs_dax_holder_operations`, a `const struct dax_holder_operations` implemented in `xfs_notify_failure.c`. Its important member is the `notify_failure` callback.

## Control Flow
This header is included where XFS registers itself as the holder of a DAX device. The DAX core later calls the registered operation, and control transfers to XFS failure translation, rmap lookup, process killing, health reporting, and shutdown logic.

## Dependencies
It depends on the Linux DAX type `struct dax_holder_operations`; the concrete implementation pulls in XFS mount, reverse-map, realtime, transaction, and health monitor code.

## Integration Points
The callback connects storage/media failure notification to XFS mount state. It is a boundary between the generic DAX subsystem and XFS-specific ownership mapping, log-device handling, and filesystem shutdown policy.

## Risks
This header intentionally hides all details except the operations table. Any registration site must ensure the DAX holder private pointer is an initialized `struct xfs_mount` matching the implementation assumptions.

## Test/Build Signals
Build signals include successful resolution of `struct dax_holder_operations` and `xfs_dax_holder_operations`. Runtime signals are DAX notify callbacks reaching XFS, media events being reported, and correct behavior for data, realtime, and external log devices.
