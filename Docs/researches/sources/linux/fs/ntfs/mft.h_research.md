# Research: sources/linux/fs/ntfs/mft.h

## Purpose
`mft.h` declares the NTFS MFT record API used by inode, attribute, directory, and writeback code. It is the public contract for mapping, dirtying, writing, allocating, freeing, validating, and writeback-marking MFT records.

## Important APIs/Data Structures
- `map_mft_record()` and `unmap_mft_record()` expose the map/unmap lifetime for a base or extent `struct ntfs_inode`.
- `map_extent_mft_record()` plus inline `unmap_extent_mft_record()` handle extent records associated with a base inode.
- `mark_mft_record_dirty()` wraps `__mark_mft_record_dirty()` and avoids duplicate dirty marking with `NInoTestSetDirty()`.
- `write_mft_record()` locks `ni->folio`, delegates to `write_mft_record_nolock()`, and unlocks.
- `ntfs_mft_record_alloc()` and `ntfs_mft_record_free()` manage MFT record allocation state.
- `ntfs_mft_records_write()`, `ntfs_sync_mft_mirror()`, `ntfs_mft_record_check()`, `ntfs_mft_writepages()`, and `ntfs_mft_mark_dirty()` expose lower-level write/check operations.

The header includes `inode.h`, so the primary data structure crossing the API is `struct ntfs_inode`; most functions also use `struct ntfs_volume`, `struct mft_record`, `struct folio`, and Linux writeback structures.

## Control Flow
Callers map records before inspecting or mutating record contents, mark them dirty before unmapping when changed, and use `write_mft_record()` when a synchronous or explicit write is required. The inline dirty helper only calls the external dirty implementation on the transition from clean to dirty. The inline write helper serializes record writes at the folio level so neighboring records in the same folio are not raced by page-cache writeback.

## Dependencies
The header depends on Linux highmem and pagemap types for folio/page-cache work and on NTFS inode definitions for `struct ntfs_inode` and dirty-state helpers. Implementations live primarily in `mft.c`, with indirect dependency on MST fixup, bitmap, runlist, and attribute code.

## Integration Points
Directory operations use allocation and mapping during create/link/unlink/rename. Attribute list and non-resident attribute code use extent mapping. Writeback code registers `ntfs_mft_writepages()` through `$MFT` address-space operations. Metadata mutation sites should use `mark_mft_record_dirty()` instead of calling `__mark_mft_record_dirty()` directly.

## Risks
The API assumes the caller follows map/dirty/unmap discipline. Unmapping a modified record without dirtying it can lose metadata updates. Calling `write_mft_record()` with an unmapped inode or unlocked/inconsistent folio state violates assumptions in `mft.c`. Extent record callers must respect base/extent reference ownership and sequence validation.

## Test/Build Signals
Compilation verifies prototypes against users in inode, attribute, namei, and writeback code. Behavioral signals are clean metadata persistence after create/delete/rename, correct `$MFTMirr` updates, and no lockdep complaints around `write_mft_record()` or extent mapping paths.
