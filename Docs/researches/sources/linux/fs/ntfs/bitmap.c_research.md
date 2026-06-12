# Research: sources/linux/fs/ntfs/bitmap.c

## Purpose
`bitmap.c` implements NTFS bitmap operations for cluster trimming and setting or clearing bit ranges inside bitmap attributes. It is used for volume free-space maintenance and metadata bitmap updates.

## Important APIs/data structures
- `ntfs_trim_fs(struct ntfs_volume *vol, struct fstrim_range *range)` scans the volume LCN bitmap for zero bits and issues block-device discard requests for sufficiently large free ranges.
- `__ntfs_bitmap_set_bits_in_run(struct inode *vi, s64 start_bit, s64 count, u8 value, bool is_rollback)` sets or clears a contiguous bit range, with rollback support on folio mapping failure.
- Uses `struct ntfs_volume`, `struct ntfs_inode`, VFS `struct inode`, `struct folio`, `struct fstrim_range`, page-cache indices, and bitmap words/bytes.

## Control flow
- Trim converts byte offsets to cluster numbers, clamps the end to `vol->nr_clusters`, allocates readahead state, walks bitmap folios, maps each folio locally, finds free bit runs with `find_next_zero_bit` and `find_next_bit`, aligns discard ranges to device granularity, and calls `blkdev_issue_discard`.
- Bit setting validates arguments, maps the first folio, handles a partial first byte bit-by-bit, bulk-fills full bytes with `memset`, advances folios as needed, and handles a partial final byte.
- When operating on the volume `$Bitmap` (`FILE_Bitmap`), it calls `ntfs_set_lcn_empty_bits` alongside byte mutations to keep free-space side state synchronized.
- On failure after partially modifying bits, the function recursively calls itself with the opposite value and `is_rollback=true` to undo the modified prefix; rollback failure marks the volume erroneous.

## Dependencies
- Includes `<linux/bitops.h>`, `<linux/blkdev.h>`, `bitmap.h`, and `ntfs.h`.
- Depends on folio page-cache reads, local kmap, block discard APIs, bit scanning helpers, volume cluster/byte conversion helpers, and NTFS error/debug macros.

## Integration points
- The cluster allocator/free paths can use the set/clear wrappers declared in `bitmap.h`.
- Filesystem trim (`FITRIM`) uses `ntfs_trim_fs` to discard free clusters based on the LCN bitmap.
- Volume free-space accounting is tied to the `FILE_Bitmap` special case.

## Risks
- `count == 0` makes `end_index = (start_bit + cnt - 1) ...`, which underflows before any early success path.
- Rollback only handles folio mapping failures after partial mutation; logic bugs or later writeback failures are outside its scope.
- Trim alignment uses discard granularity and cluster conversion; incorrect alignment can skip valid discard opportunities or request unsupported ranges.
- Correctness depends on bitmap folio size assumptions and page-cache mapping of bitmap attributes.

## Test/build signals
- Build should confirm folio and discard APIs match the kernel version.
- Tests should cover bit ranges crossing byte and page boundaries, rollback after injected mapping failure, `FILE_Bitmap` free-space side effects, zero-length handling, trim start/end clamping, and discard minimum-length filtering.
