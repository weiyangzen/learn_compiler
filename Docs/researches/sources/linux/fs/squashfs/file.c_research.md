# Research: sources/linux/fs/squashfs/file.c

## Purpose
Implements regular-file reads, readahead, sparse/hole seeking, fragment tail reads, and the metadata index cache that maps logical block indexes to compressed data block locations.

## Important APIs/Data Structures
- `squashfs_aops` provides `.read_folio` and `.readahead`.
- `squashfs_file_operations` provides read, mmap, splice, lease, and custom `llseek` for `SEEK_DATA`/`SEEK_HOLE`.
- `struct meta_index` and `struct meta_entry` cache block-list traversal for large files.
- `read_blocklist_ptrs()` and `read_blocklist()` locate compressed block sizes and disk offsets.
- `squashfs_copy_cache()` copies decompressed cached blocks into folios.

## Control Flow
A folio read computes the SquashFS block index and expected output size. It reads the block list to find the compressed block, handles sparse blocks as zero-filled pages, dispatches normal blocks to the configured `squashfs_readpage_block()`, or reads the tail fragment from the fragment cache. Readahead expands to block boundaries, batches pages, and decompresses full SquashFS blocks or fragments into page-cache pages. Seek-hole/data scans block-list sizes to distinguish sparse and data blocks.

## Dependencies
Depends on page cache, readahead, folio mapping, private inode fields, `squashfs_read_metadata()`, `squashfs_read_data()`, `squashfs_get_fragment()`, and the `file_cache.c` or `file_direct.c` implementation of `squashfs_readpage_block()`.

## Integration Points
Regular inodes from `inode.c` attach these ops. `file_cache.c` reuses `squashfs_copy_cache()`, while direct read mode uses `page_actor` to bypass the intermediate data cache.

## Risks
Block-list traversal and meta-index caching are complex and sensitive to corrupt sizes, offsets, and sparse blocks. Readahead must unlock and put all pages on every path. Tail fragments require file size not to be block-aligned. `SEEK_DATA`/`SEEK_HOLE` depends on size-zero block-list entries.

## Test/Build Signals
Read tests should cover small files, large files requiring meta-index slots, sparse files, tail fragments, mmap/read_iter, readahead, and `lseek(SEEK_DATA/SEEK_HOLE)`. Corrupt block lists should return I/O errors without page-cache leaks.
