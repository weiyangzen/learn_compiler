# Research: sources/linux/fs/xfs/libxfs/xfs_metafile.c

## Purpose
Provides metadata-file type naming, metadata inode flag management, and block reservation accounting for metadata files, especially realtime metadata btrees under the metadir feature.

## Important APIs and Data Structures
Exports `xfs_metafile_type_str`, `xfs_metafile_set_iflag`, `xfs_metafile_clear_iflag`, `xfs_metafile_resv_critical`, `xfs_metafile_resv_alloc_space`, `xfs_metafile_resv_free_space`, `xfs_metafile_resv_free`, and `xfs_metafile_resv_init`. Uses mount reservation fields `m_metafile_resv_target`, `m_metafile_resv_used`, `m_metafile_resv_avail`, and `m_metafile_resv_lock`.

## Control Flow
Type lookup scans a static enum-to-string table. Setting metadata flags clears permission bits, sets root ownership, applies required inode flags, clears DAX, records the metadata type, logs the inode, and moves inode stats from active to metadata. Reservation initialization frees any old reservation, walks realtime groups, computes used and target blocks for rtrmap and rtrefcount btrees, hides unused reserved blocks from free space, and records target/used/available counts. Allocation consumes reservation first, then free blocks or transaction reservations, updates superblock counters, inode block count, and used count. Freeing reverses the accounting and refills the reservation up to target.

## Dependencies
Depends on metadir feature predicates, inode and transaction logging, superblock free-space counters, allocation args, realtime group iteration, rtrmap/rtrefcount reserve calculators, tracepoints, error injection, and mount reservation locking.

## Integration Points
Called by metadir creation to mark metadata inodes and by allocation/free paths for metadata btrees to keep reserved block accounting coherent. External iget hooks in the header connect kernel and userspace-specific inode loading.

## Risks
Reservation accounting touches in-core and on-disk free block counters; mismatches can leak or double-count space. The reservation is currently tailored to rtrmap and rtrefcount btrees, so new metadata btrees must update the target calculation. Metadata flag changes also alter inode stats and must be paired correctly when clearing flags.

## Test and Build Signals
Build coverage requires realtime group, allocation, and metadata btree helpers. Runtime signals include reservation initialization on metadir filesystems, critical-reservation detection, metadata btree block allocation/free, mount/unmount reservation cleanup, and correct active/metadata inode statistics.
