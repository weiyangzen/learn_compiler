# Research: sources/linux/fs/btrfs/tests/extent-io-tests.c

## Purpose
This file tests extent I/O tree range handling, delalloc page locking, extent-buffer bitmap helpers, clear-bit search, and extent-buffer memory copy/move operations.

## Important APIs/data structures
The test entry point is `btrfs_test_extent_io(u32 sectorsize, u32 nodesize)`. Important helpers include `test_find_delalloc()`, `test_find_first_clear_extent_bit()`, `test_eb_bitmaps()`, `test_eb_mem_ops()`, `process_page_range()`, `dump_extent_io_tree()`, `check_eb_bitmap()`, and `verify_eb_and_memory()`. It uses `struct extent_io_tree`, `struct extent_state`, `struct extent_buffer`, folio/page-cache APIs, and extent-buffer bitmap/memory functions.

## Control flow
`test_find_delalloc()` creates dirty page-cache pages, marks delalloc ranges in an inode I/O tree, calls `find_lock_delalloc_range()` across overlapping and non-overlapping search windows, verifies returned ranges, and checks that pages in found ranges are locked. `test_find_first_clear_extent_bit()` builds an extent state tree and verifies holes or ranges lacking requested bits. `test_eb_bitmaps()` compares extent-buffer bit operations against a normal bitmap over full, partial, cross-byte, cross-page, and pseudo-random patterns. `test_eb_mem_ops()` mirrors writes, copies, and moves into normal memory and an extent buffer, then compares contents.

## Dependencies
The tests depend on page cache and folio APIs, Btrfs extent I/O tree code, extent-buffer operations, dummy fs/root/inode helpers, and kernel random bytes for memory-operation initialization.

## Integration points
These tests cover lower-level primitives used by buffered writeback, delalloc discovery, bitmap manipulation in metadata buffers, and memory movement inside extent buffers. They are run from the common sanity runner after extent-buffer tests.

## Risks
The delalloc test uses page-cache state and explicit dirty/lock handling, so cleanup correctness is important to avoid leaked pages or locks. The expected `find_lock_delalloc_range()` behavior includes a comment noting that max-bytes fallback assumptions may need updating if production search semantics change. Bitmap and memory tests are strong for offset arithmetic but do not cover highmem-specific behavior beyond page-straddling layout.

## Test/build signals
Success is zero return from `btrfs_test_extent_io()`. Failures dump extent I/O tree contents for range tests or byte-level differences for extent-buffer memory tests. Allocation and page lookup failures return negative errno.
