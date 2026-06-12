# Research: sources/linux/fs/xfs/xfs_notify_failure.c

## Purpose
`xfs_notify_failure.c` handles DAX media failure notifications for XFS. It translates device byte ranges into filesystem blocks, finds affected file mappings via reverse maps, kills processes mapping poisoned DAX ranges, invalidates DAX cache on pre-removal, reports media health events, and shuts down the filesystem when metadata/log corruption is implied.

## Important APIs/Data Structures
The exported integration object is `xfs_dax_holder_operations` with `.notify_failure = xfs_dax_notify_failure`. `struct xfs_failure_info` carries group-relative failed block range, memory-failure flags, and whether a shutdown is needed. Internal helpers compute page offsets/counts (`xfs_failure_pgoff`, `xfs_failure_pgcnt`), process rmap records (`xfs_dax_failure_fn`), freeze/thaw the superblock for pre-remove, translate DAX byte ranges to basic-block ranges, handle log-device failures, and scan AG or RTG rmap btrees.

## Control Flow
The DAX callback verifies the superblock is born, dispatches external log failures separately, and otherwise scans either the data AGs or realtime groups matching the failed DAX device. Range translation clips a DAX offset/length to the filesystem's partition on the block device, with `(0, U64_MAX)` meaning the entire device. Data/RT failure handling reports the media event, requires rmapbt support, optionally freezes the filesystem for `MF_MEM_PRE_REMOVE`, allocates an empty transaction, iterates affected groups, opens the appropriate rmap cursor, queries reverse maps in the failed range, and calls `xfs_dax_failure_fn`. The callback skips non-inode owners only for pre-remove; otherwise metadata or lookup errors request shutdown. For inode owners, it gets incore inodes, maps failure range to page offsets, calls `mf_dax_kill_procs` for DAX mappings, invalidates pages during pre-remove, reports data loss, and releases the inode. Final policy force-unmounts on pre-remove or corrupt-shuts down on errors/metadata hits.

## Dependencies
This file depends on DAX, memory-failure flags, VFS freeze/thaw, fserror reporting, XFS rmap/rtrmap btrees, transactions, AG/RT group iteration, inode cache, realtime allocation helpers, and health monitor reporting. It also uses logging and shutdown helpers from mount/message infrastructure.

## Integration Points
The file bridges Linux DAX device events to XFS ownership metadata. It integrates with `xfs_mount` device targets (`m_ddev_targp`, `m_logdev_targp`, `m_rtdev_targp`), rmapbt metadata, incore inode lookup, and health monitoring. Its shutdown decisions feed the global XFS mount opstate.

## Risks
Without rmapbt, XFS cannot identify owning files and returns `-EOPNOTSUPP`. Non-inode owners in a regular media failure imply metadata/log risk and lead to shutdown. Freeze/thaw during pre-remove deliberately proceeds through errors because the device is being removed. Range arithmetic clips to device boundaries; mistakes here could miss poisoned blocks or over-report unaffected ranges.

## Test/Build Signals
Build signals include availability of DAX holder operations, rmap/rtrmap helpers, and memory-failure APIs. Runtime signals should include correct `-ENXIO` for out-of-filesystem ranges, `-EOPNOTSUPP` without rmapbt, health reports for data/log/RT devices, process kill attempts for DAX mappings, forced unmount on pre-remove, and corrupt shutdown on affected metadata or log ranges.
