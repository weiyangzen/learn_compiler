# Research: sources/linux/fs/ntfs/mft.c

## Purpose
`mft.c` implements NTFS master file table record lifetime, validation, mapping, allocation, freeing, mirroring, and writeback. It is the core metadata allocator for files, directories, and extent records, and it bridges logical MFT records to folios, BIO writes, `$MFT/$BITMAP`, `$MFTMirr`, runlists, and attribute records.

## Important APIs/Data Structures
- `ntfs_mft_record_check()` validates FILE magic, USA fields, allocation size, in-use size, attribute alignment, and attribute offset bounds.
- `map_mft_record()`, `unmap_mft_record()`, and `map_extent_mft_record()` manage mapped record copies in `ntfs_inode::mrec`, pinned folios, reference counts, and extent attachment to a base inode.
- `mark_mft_record_dirty()` via `__mark_mft_record_dirty()` marks the base VFS inode `I_DIRTY_DATASYNC`.
- `write_mft_record_nolock()` writes a dirty mapped record and synchronizes `$MFTMirr` when needed.
- `ntfs_mft_record_alloc()` and `ntfs_mft_record_free()` allocate and release records, including bitmap, sequence number, extent, and rollback handling.
- `ntfs_mft_writepages()` and `ntfs_mft_mark_dirty()` provide `$MFT` address-space writeback integration.

Key data structures are `struct ntfs_volume`, `struct ntfs_inode`, `struct mft_record`, `struct attr_record`, `struct folio`, `struct runlist_element`, and Linux `bio`.

## Control Flow
Read mapping computes a page-cache index and offset from an MFT number, reads the `$MFT` folio, copies one record into a private buffer, applies MST post-read fixups, validates the copy, and pins the folio until unmap. Extent mapping first checks the base inode's attached extent list, otherwise creates an extent inode, maps it, verifies sequence numbers, and appends it under `extent_lock`.

Allocation searches `$MFT/$BITMAP` for a free bit, extends bitmap allocation or initialized size if needed, extends `$MFT/$DATA` allocation if the record is past initialized data, formats new records, marks the selected record in use, maps it into the caller's inode, and updates free-record counters. Failure paths clear bitmap bits, roll back sizes where possible, and set the volume error flag if metadata may be inconsistent.

Writeback has two paths. Direct record writeback copies the private record into the pinned folio, applies pre-write MST fixups, writes one or more BIOs based on `mft_lcn[]`, and mirrors low-numbered records. Page writeback scans records in a dirty folio, asks `ntfs_may_write_mft_record()` whether each is safe to write, builds BIOs by cluster layout, mirrors relevant records, and releases deferred inode references after unlocking the folio.

## Dependencies
This file depends on `bitmap.h` for bitmap updates, `lcnalloc.h` for cluster allocation/freeing, `mft.h` for declarations, `ntfs.h` for conversion macros and MST prototypes, and wider NTFS attribute/runlist helpers such as `ntfs_attr_lookup()`, `ntfs_mapping_pairs_build()`, `ntfs_runlists_merge()`, and `ntfs_get_block_mft_record()`. It also uses Linux folio, iomap, writeback, BIO, and inode-cache APIs.

## Integration Points
`namei.c` calls allocation/free and mapping while creating and deleting objects. Attribute code uses extent allocation through `map_extent_mft_record()` and dirty marking. The `$MFT` address-space operations call `ntfs_mft_writepages()`. Mirror synchronization writes `$MFTMirr` for records below `vol->mftmirr_size`.

## Risks
The main risks are metadata inconsistency during partial allocation rollback, stale extent sequence references, deadlocks from lock order between folios, inode locks, runlist locks, and MFT record locks, and use-after-free around asynchronous BIOs. The code mitigates these with `memalloc_nofs`, deferred `iput()`, `folio_get()` for async BIOs, careful lock nesting, dirty redrive on `-ENOMEM`, and `NVolSetErrors()` when rollback is incomplete.

## Test/Build Signals
Build signals include successful compilation against folio, BIO, iomap, and inode-cache APIs. Runtime signals are mount/create/delete workloads that extend `$MFT`, fsync/writeback of dirty metadata, mirror updates, and chkdsk-clean unmounts. Error-path coverage should include full-volume allocation, bitmap extension, MFT data extension, stale extent references, and simulated BIO failures.
