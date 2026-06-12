# Research: sources/linux/fs/xfs/libxfs/xfs_alloc_btree.c

## Purpose
`xfs_alloc_btree.c` implements the btree operation vectors for XFS allocation-group free-space btrees: bnobt ordered by start block and cntbt ordered by extent length then start block. It provides cursor construction, block allocation/free through the AGFL, key comparison, record verification, buffer verification, staged-root commit support, max-record/height calculations, and cursor-cache lifecycle.

## Important APIs/data structures
- `xfs_bnobt_ops` and `xfs_cntbt_ops` are the two `struct xfs_btree_ops` instances used by generic btree code.
- `xfs_bnobt_buf_ops` and `xfs_cntbt_buf_ops` verify and checksum btree blocks.
- Cursor constructors are `xfs_bnobt_init_cursor` and `xfs_cntbt_init_cursor`.
- `xfs_allocbt_set_root`, `xfs_allocbt_alloc_block`, and `xfs_allocbt_free_block` update AGF roots/levels and allocate/free btree blocks through the AGFL.
- Comparator and ordering helpers implement bnobt and cntbt key semantics.
- Sizing helpers include `xfs_allocbt_maxrecs`, `xfs_allocbt_maxlevels_ondisk`, and `xfs_allocbt_calc_size`.
- `xfs_allocbt_commit_staged_btree` installs a rebuilt staged btree root.

## Control flow
Generic btree operations call this file through the operation vector. When a split needs a block, `xfs_allocbt_alloc_block` pulls one from the AGFL, increments the mount allocation-btree block counter, marks the block reusable from busy state, and returns a short pointer. When a join frees a block, `xfs_allocbt_free_block` pushes it back to the AGFL, decrements the counter, and records a busy extent with discard skipped.

Cursor initialization allocates a generic btree cursor with the correct ops, holds the perag group, attaches the AGF buffer, and derives tree height from AGF if available. Verification checks magic, CRC/v5 headers, level bounds from initialized perag state or global maxlevels, and generic AG-block btree structure. Staged commit writes fake-root information into AGF roots and levels and logs the modified AGF fields.

## Dependencies
This file depends on generic XFS btree infrastructure, btree staging, allocation AGFL APIs from `xfs_alloc.c`, extent-busy tracking, trace/error/health support, transaction buffers, mount maxlevel/minrec arrays, and perag cached btree heights. Online repair optionally supplies temporary repair btree-height limits.

## Integration points
The allocator uses bnobt/cntbt cursors for all free-space searches and updates. Growfs header initialization uses the buffer ops and btree ops to create root blocks. Online repair uses staged btrees and commit support to replace free-space btrees. AGF verification and allocation accounting rely on the roots and levels maintained here.

## Risks
The two btrees must preserve different sort orders over the same free-space records. Comparator or ordering mistakes can make allocation search miss records or corrupt btrees. Btree block allocation depends on a correctly maintained AGFL; failures here affect all btree splits. Verifier level bounds must allow recovery/grow/repair contexts without accepting corrupt blocks. Staged commits require callers to invalidate old btree blocks correctly.

## Test/build signals
Build coverage should include online repair enabled and disabled, CRC and non-CRC formats where supported, and btree-in-memory support. Runtime signals include bnobt/cntbt split and join workloads, AGFL exhaustion/refill, verifier rejection of bad magic/level/CRC blocks, online repair staged btree replacement, and free-space btree height calculations for large fragmented AGs.
