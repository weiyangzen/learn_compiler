# Research: sources/linux/fs/ntfs/aops.c

## Purpose
`aops.c` implements NTFS address-space operations for page-cache reads, readahead, writeback, block mapping, swap activation, and MFT-specific writeback integration using iomap.

## Important APIs/Data Structures
Key functions include `ntfs_read_folio()`, `ntfs_readahead()`, `ntfs_writepages()`, `ntfs_bmap()`, `ntfs_swap_activate()`, and `ntfs_iomap_read_end_io()`. Exported operation tables are `ntfs_aops` and `ntfs_mft_aops`. Important structures include `struct ntfs_inode`, `struct ntfs_volume`, `struct iomap_read_folio_ctx`, `struct iomap_writepage_ctx`, runlist state, initialized size, and folios.

## Control Flow
Read flow rejects encrypted attributes, delegates compressed nonresident data to `ntfs_read_compressed_block()`, and otherwise submits iomap reads with a custom bio endio that zeroes bytes beyond initialized size before completing folio read. Readahead skips resident and compressed data and otherwise uses iomap. Writeback rejects shutdown volumes, ignores resident attributes, rejects encrypted files, and delegates to `iomap_writepages()`. `ntfs_bmap()` validates attribute type/state, checks initialized size, translates VCN to LCN under the runlist lock, treats holes/errors as zero, and converts cluster addresses to block numbers.

## Dependencies
The file depends on NTFS internal headers for attributes, MFT, volume/inode flags, runlists, debug logging, compression, and iomap operations. It also depends on Linux iomap, folio, bio, writeback, filemap migration, and swapfile helpers.

## Integration Points
The NTFS inode setup code installs `ntfs_aops` for normal files and `ntfs_mft_aops` for MFT mappings. The NTFS Makefile links this file with `iomap.o`, `compress.o`, `mft.o`, runlist, inode, and writeback-related components.

## Risks
Initialized-size zeroing must be exact or stale disk data may be exposed. `bmap()` cannot distinguish holes from errors or physical block zero, so callers get lossy results. Encrypted files are unsupported in these paths. Compressed data has separate handling and readahead is skipped. Runlist translation and size locking must remain consistent with concurrent file changes.

## Test/Build Signals
Build signals require `CONFIG_NTFS_FS` with `FS_IOMAP`. Runtime tests should cover normal reads, reads crossing initialized size, sparse files, compressed files, encrypted-file rejection, readahead on nonresident files, writeback on regular and MFT mappings, `bmap()` on allocated and sparse ranges, shutdown-volume writeback failure, and swapfile activation.
