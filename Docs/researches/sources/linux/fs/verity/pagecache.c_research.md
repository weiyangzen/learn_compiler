# Research: sources/linux/fs/verity/pagecache.c

## Purpose
`pagecache.c` provides generic helper implementations for filesystems that store fs-verity Merkle tree pages in the inode pagecache. The helpers read and readahead Merkle tree pages after the filesystem adjusts tree-relative indexes to real pagecache indexes.

## Important APIs/data structures
The exported APIs are `generic_read_merkle_tree_page(struct inode *inode, pgoff_t index)` and `generic_readahead_merkle_tree(struct inode *inode, pgoff_t index, unsigned long nr_pages)`. They operate on `struct folio`, `struct page`, and inode mapping state.

## Control flow
`generic_read_merkle_tree_page()` calls `read_mapping_folio()` and returns the page within the folio corresponding to the requested index. `generic_readahead_merkle_tree()` checks whether the first folio is absent or not uptodate, then initializes a readahead control and starts unbounded pagecache readahead. It releases any folio reference it acquired.

## Dependencies
The file depends on pagecache, folio, readahead, and export-symbol APIs. `generic_readahead_merkle_tree()` requires the inode mapping invalidate lock to be held by the caller, as asserted by `lockdep_assert_held()`.

## Integration points
Filesystem-specific fs-verity operations can wrap these helpers after translating Merkle tree logical page indexes to actual storage/pagecache offsets. `read_metadata.c`, `verify.c`, and filesystem read paths indirectly rely on these helpers through `s_vop->read_merkle_tree_page` and `s_vop->readahead_merkle_tree`.

## Risks
The helpers assume the caller has already adjusted indexes correctly; an incorrect offset would read or prefetch the wrong metadata. Readahead locking requirements must be obeyed to avoid races with pagecache invalidation. `read_mapping_folio()` errors are propagated as encoded page errors and must be handled by callers.

## Test/build signals
Tests should cover filesystems using the generic helpers for Merkle-tree reads, error propagation from pagecache reads, readahead with missing and non-uptodate folios, and lockdep validation of invalidate-lock usage.
