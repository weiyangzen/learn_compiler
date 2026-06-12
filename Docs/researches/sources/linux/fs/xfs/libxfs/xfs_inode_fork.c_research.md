# Research: sources/linux/fs/xfs/libxfs/xfs_inode_fork.c

## Purpose
Formats, verifies, allocates, destroys, and flushes the in-core data, attribute, and COW forks of XFS inodes. It converts local, extents, btree, device, and metadata-btree fork representations between on-disk and in-memory forms.

## Important APIs and Data Structures
Uses `struct xfs_ifork`, `struct xfs_dinode`, `struct xfs_btree_block`, `struct xfs_bmbt_irec`, and `struct xfs_inode_log_item`. Public APIs include `xfs_init_local_fork`, `xfs_iformat_data_fork`, `xfs_ifork_init_attr`, `xfs_ifork_zap_attr`, `xfs_iformat_attr_fork`, `xfs_broot_alloc`, `xfs_broot_realloc`, `xfs_idata_realloc`, `xfs_idestroy_fork`, `xfs_iextents_copy`, `xfs_iflush_fork`, `xfs_iext_state_to_fork`, `xfs_ifork_init_cow`, local fork verifiers, `xfs_iext_count_extend`, and `xfs_ifork_is_realtime`.

## Control Flow
Data fork formatting initializes extent counts and need-extents state, then dispatches by inode mode and disk fork format. Local forks copy inline data and verify directories or symlinks; extent forks validate each disk record and insert into the in-core extent tree; btree forks copy and convert the on-disk root while deferring full extent reads. Attribute fork formatting follows the same local/extents/btree split and zaps the attr fork on error. Flush chooses serialization by current fork format, copying inline data, extents, btree roots, device numbers, or metadata btrees into the dinode.

## Dependencies
The file depends on bmap and bmap-btree conversions, directory and attr shortform verifiers, symlink verification, realtime metadata btree helpers, inode item log flags, transaction logging, tracepoints, kernel allocation, and the in-core extent tree implementation.

## Integration Points
`xfs_inode_buf.c` calls the formatting functions during inode load. Inode item flush uses `xfs_iflush_fork` to serialize modified fork contents. Bmap, attr, reflink, and repair paths use the allocation and extent-count helpers. Metadata file support plugs in via `xfs_iformat_rtrmap`, `xfs_iformat_rtrefcount`, `xfs_iflush_rtrmap`, and `xfs_iflush_rtrefcount`.

## Risks
Fork format and log flag mismatches are expected during format transitions, so flush must respect current format. The acquire/release ordering around `if_needextents` protects readers from observing an unread btree fork with an invalid format. Extent-count upgrades must not overflow small counters or allow unsupported large counters. Incorrect local data sizing can cause memory misuse or false corruption reports.

## Test and Build Signals
Build coverage requires bmap, attr, directory, symlink, and realtime metadata helpers. Runtime signals include loading local directories/symlinks, extent and btree-backed files, attr forks, reflink COW forks, metadata btree files, and flushing each fork format without verifier failures.
