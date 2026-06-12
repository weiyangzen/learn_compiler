# Research: sources/linux/fs/ntfs/ntfs.h

## Purpose
`ntfs.h` is the central include for the NTFS driver subset. It defines shared constants, conversion macros, inline unit-conversion helpers, global cache/operation declarations, superblock access helpers, and cross-file function prototypes.

## Important APIs/Data Structures
- Constants include `NTFS_DEF_PREALLOC_SIZE`, `STANDARD_COMPRESSION_UNIT`, `MAX_COMPRESSION_CLUSTER_SIZE`, `NTFS_BLOCK_SIZE`, `NTFS_MAX_NAME_LEN`, and case-sensitivity flags.
- Macros convert between bytes, clusters, sectors, folio indexes, and MFT record offsets, for example `NTFS_MFT_NR_TO_PIDX()`, `NTFS_MFT_NR_TO_POFS()`, `NTFS_B_TO_SECTOR()`, and `NTFS_CLU_TO_B()`.
- Inline helpers provide typed equivalents such as `ntfs_bytes_to_cluster()`, `ntfs_mft_no_to_pidx()`, and `ntfs_cluster_to_poff()`.
- `NTFS_SB()` retrieves `struct ntfs_volume` from `super_block::s_fs_info`.
- Extern declarations expose slab caches, VFS operation tables, MST helpers, Unicode conversion helpers, compression helpers, superblock helpers, and ioctl hooks.

Primary data structures are imported from `volume.h`, `layout.h`, and `inode.h`.

## Control Flow
This header has no runtime control flow beyond inline conversions. Its role is to standardize arithmetic used throughout the driver. MFT, runlist, writeback, and allocation code depend on these conversions to map logical NTFS positions to Linux page-cache and block-device positions.

## Dependencies
It includes Linux kernel headers for filesystem, paging, NLS, module, SMP, and uid/gid types. It includes NTFS `volume.h`, `layout.h`, and `inode.h`, making it a broad dependency that can pull common layout and inode definitions into most NTFS implementation files.

## Integration Points
Every listed `.c` file except some narrow headers depends directly or indirectly on `ntfs.h`. The operation-table externs connect NTFS implementation files to superblock/inode setup. The conversion helpers are integration glue between NTFS on-disk units and Linux folios, sectors, and clusters.

## Risks
The arithmetic macros assume valid volume geometry and shifts. Incorrect `mft_record_size_bits`, `cluster_size_bits`, or page-size assumptions can misplace MFT records or BIO sectors. Because this header is broad, changes can create widespread rebuilds or subtle ABI-like contract changes across the driver.

## Test/Build Signals
Build signals are global: almost any NTFS compile failure can surface here if prototypes or included types drift. Runtime signals include correct record lookup by MFT number, correct BIO sector targeting, and stable behavior across volumes with different cluster and MFT record sizes.
