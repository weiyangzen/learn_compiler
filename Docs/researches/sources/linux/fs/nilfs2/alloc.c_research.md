# Research: sources/linux/fs/nilfs2/alloc.c

## Purpose
`alloc.c` implements NILFS2's persistent object allocator for metadata entries such as DAT entries and disk inodes. It manages block groups containing descriptors, bitmaps, and entry blocks; provides prepare/commit/abort allocation and free protocols; counts allocator capacity; deletes empty entry/bitmap blocks; and maintains a small buffer-head cache for allocator metadata.

## Important APIs/Data Structures
- Public allocation APIs include `nilfs_palloc_init_blockgroup`, `nilfs_palloc_get_entry_block`, `nilfs_palloc_entry_offset`, `nilfs_palloc_count_max_entries`, `nilfs_palloc_prepare_alloc_entry`, `nilfs_palloc_commit_alloc_entry`, `nilfs_palloc_abort_alloc_entry`, `nilfs_palloc_prepare_free_entry`, `nilfs_palloc_commit_free_entry`, `nilfs_palloc_abort_free_entry`, and `nilfs_palloc_freev`.
- Cache APIs include `nilfs_palloc_setup_cache`, `nilfs_palloc_clear_cache`, and `nilfs_palloc_destroy_cache`.
- Internal geometry helpers compute groups per descriptor block, group count, group/offset pairs, descriptor block offsets, bitmap block offsets, entry block offsets, and folio byte offsets.
- `struct nilfs_palloc_req` is the transaction object carrying the entry number and pinned descriptor/bitmap/entry buffer heads.
- `struct nilfs_palloc_cache` stores previous descriptor, bitmap, and entry buffers with a spinlock.

## Control Flow
Initialization allocates per-metadata-file block-group locks, sets the entry size, and derives blocks per group and per descriptor block. Allocation starts from the requested entry number, scans descriptor blocks for a group with free entries, reads or creates the group's bitmap, atomically sets a free bit, decrements the descriptor free count, and returns pinned descriptor and bitmap buffers in the request. The caller then either commits by marking buffers dirty and dropping references, or aborts by clearing the bit, restoring the free count, and releasing buffers.

Freeing has a similar prepare/commit/abort shape. `nilfs_palloc_prepare_free_entry` pins descriptor and bitmap buffers. Commit clears the bitmap bit, increments the free count, marks metadata dirty, and releases buffers. `nilfs_palloc_freev` batches frees by group and entry block, tracks entry blocks that become empty, deletes empty entry blocks, updates descriptor counts, and deletes a bitmap block when an entire group becomes free.

## Dependencies
This file depends on kernel buffer heads, folios, bit operations, slab allocation, spinlocks, and endian helpers. Local dependencies include `mdt.h` for metadata-file operations and `alloc.h` for public declarations. It calls `nilfs_mdt_get_block`, `nilfs_mdt_delete_block`, `nilfs_mdt_set_entry_size`, `nilfs_mdt_mark_dirty`, `nilfs_mdt_bgl_lock`, `nilfs_bmap_last_key`, and warning helpers.

## Integration Points
- DAT and ifile code use the persistent allocator to allocate and free virtual block entries and inode entries.
- `bmap.h` wraps allocator requests through DAT pointer allocation helpers for virtual block number management.
- Metadata block deletion and lookup flows integrate with NILFS metadata files through `nilfs_mdt_*`.
- The cache is attached to `NILFS_MDT(inode)->mi_palloc_cache` and must be initialized before allocator operations.

## Risks
- Prepare/commit/abort ordering is critical; losing a buffer reference or failing to roll back a set bit corrupts allocator state.
- Atomic bitmap operations and descriptor free counts must use the same per-group lock to avoid races.
- Block geometry depends on inode block size and entry size; off-by-one errors can point to the wrong descriptor, bitmap, or entry block.
- `nilfs_palloc_freev` assumes grouping behavior in the input sequence; unusual ordering can reduce batching effectiveness and must still preserve correctness.
- Deleting empty entry or bitmap blocks is best-effort with warnings; failure paths must not leave counts inconsistent.

## Test/Build Signals
- Build coverage comes from `CONFIG_NILFS2_FS` through `alloc.o`.
- Runtime validation should allocate, abort, commit, free, and batch-free inode/DAT entries across group boundaries.
- Tests should cover wrapping and non-wrapping allocation, full groups, empty groups, descriptor block growth limits, metadata read/write errors, and allocator cache clearing/destroying.
- Filesystem checking or mount/recovery tests should catch bitmap/free-count mismatches after crash-like interruption around commit paths.
