# Research: sources/linux/fs/minix/itree_common.c

## Purpose

This file is a generic indirect-block tree implementation included by the Minix V1 and V2 itree translation units. It maps logical file blocks to disk blocks, allocates missing indirect branches, truncates block trees, and computes the number of filesystem blocks consumed by a file. The including file supplies `block_t`, `DEPTH`, `DIRECT`, `i_data()`, byte-order conversion, and `block_to_path()`.

## Important APIs and Data Structures

- `Indirect` records one link in an indirect chain: pointer location `p`, expected key value, and the buffer head containing that pointer.
- `pointers_lock` serializes updates to in-memory and indirect-block pointers while permitting read-side chain verification.
- `get_block()` is the core mapper used by `V1_minix_get_block()` and `V2_minix_get_block()`.
- `get_branch()` walks direct/indirect pointers and returns either a complete chain or the first missing/failed link.
- `alloc_branch()` allocates data/metadata blocks for a missing suffix of the chain.
- `splice_branch()` atomically attaches a newly allocated branch after revalidating that the insertion point is still unchanged.
- `truncate()` releases blocks past `inode->i_size`.
- `nblocks()` estimates physical block usage, including indirect metadata blocks.

## Control Flow

Logical block lookup starts in `get_block()`, which asks the version-specific `block_to_path()` for offsets through the direct, indirect, double-indirect, or triple-indirect tree. `get_branch()` follows those offsets, reading indirect buffers with `sb_bread()` and verifying that earlier pointers did not change while I/O was in progress. If the full chain exists, `get_block()` maps the buffer head with `map_bh()`.

When a block is missing and creation is allowed, `get_block()` allocates the remaining branch with `alloc_branch()`. That function allocates blocks using `minix_new_block()`, initializes intermediate indirect blocks to zero, writes the next pointer, marks metadata buffers dirty through `mmb_mark_buffer_dirty()`, and rolls back partial allocation on failure. `splice_branch()` then takes the write lock, verifies the old chain is still valid and the target pointer is still empty, attaches the new branch, updates ctime, marks metadata and inode dirty, and returns. Races with truncate or another allocator produce `-EAGAIN`, causing `get_block()` to reread.

Truncation computes the first block after EOF, calls `block_truncate_page()` for partial-page zeroing, finds any shared partial indirect branch with `find_shared()`, frees detached branches recursively with `free_branches()`, releases direct data blocks with `free_data()`, clears remaining full indirect subtrees, and marks timestamps and inode dirty.

## Dependencies

The file assumes the including translation unit has included buffer-head and Minix declarations. It depends on `minix_new_block()`, `minix_free_block()`, `minix_i()`, `mmb_mark_buffer_dirty()`, `block_truncate_page()`, `mark_inode_dirty()`, and generic buffer-head helpers. It also depends on include-time constants and functions from `itree_v1.c` or `itree_v2.c`.

## Integration Points

- Included directly by `itree_v1.c` and `itree_v2.c`, so all static symbols are specialized per Minix block pointer format.
- Called indirectly from `inode.c` through `V1_minix_get_block()`, `V2_minix_get_block()`, `V1_minix_truncate()`, `V2_minix_truncate()`, `V1_minix_blocks()`, and `V2_minix_blocks()`.
- Integrates with pagecache writes through `minix_prepare_chunk()`, `block_write_begin()`, `mpage_writepages()`, and `generic_block_bmap()`.

## Risks

- This code relies on careful chain revalidation around blocking reads; weakening `verify_chain()` or lock usage can create stale-pointer allocation or freeing races.
- Allocation rollback must release both metadata buffer heads and newly allocated blocks, or failures can leak blocks.
- Truncation frees recursive metadata structures while updating shared partial branches; off-by-one errors in offsets or `first_whole` can free live blocks.
- `block_t` width and `block_to_path()` geometry are supplied externally, so assumptions must match the raw inode format exactly.
- Error handling treats missing indirect reads as `-EIO`; callers must be prepared for partial failure while preserving filesystem consistency.

## Test and Build Signals

- Build coverage should compile both V1 and V2 objects, proving the include-time specialization is valid for 16-bit and 32-bit block pointers.
- Functional tests should write sparse files, files crossing direct to indirect boundaries, files crossing double/triple-indirect boundaries where supported, and files truncated at each boundary.
- Race-oriented tests should combine writes, truncates, and fsync/writeback to exercise `-EAGAIN` rereads and metadata buffer tracking.
- Filesystem consistency checks after ENOSPC and interrupted writes are important because rollback paths are non-trivial.
