# Research: sources/linux/fs/xfs/libxfs/xfs_btree_staging.c

## Purpose
`xfs_btree_staging.c` implements staging cursors, fake roots, and bulk loading for building replacement XFS btrees off to the side before atomically committing them. The file supports AG-rooted and inode-rooted fake roots and provides the generic bulk-loader used to format a new btree from sorted records and preallocated blocks.

## Important APIs and Data Structures
- `xfs_btree_stage_afakeroot` and `xfs_btree_commit_afakeroot` switch AG-rooted cursors between regular root state and `struct xbtree_afakeroot` staging state.
- `xfs_btree_stage_ifakeroot` and `xfs_btree_commit_ifakeroot` do the same for inode-rooted cursors with `struct xbtree_ifakeroot` and the staging fork.
- `xfs_btree_bload_compute_geometry` computes target btree height and block count for a desired record count and slack policy.
- `xfs_btree_bload` constructs all leaf and node blocks, wires sibling links, derives parent keys, records fake-root metadata, and writes the formatted block list.
- Private helpers include `xfs_btree_bload_drop_buf`, `xfs_btree_bload_prep_block`, `xfs_btree_bload_leaf`, `xfs_btree_bload_node`, and geometry/slack calculators.

## Control Flow
- Staging setup asserts that the cursor is not already staged and has no transaction, stores the fake-root pointer in the cursor, sets `bc_nlevels` from the fake root, and marks `XFS_BTREE_STAGING`.
- Commit asserts staging state, clears the fake-root pointer, restores the real AG buffer or inode fork selector, clears `XFS_BTREE_STAGING`, and attaches the transaction supplied by the caller. The caller must already have logged the root change.
- Geometry computation first normalizes negative slack to about 75 percent block fill, then iterates from leaf to root, computing per-level item counts, block counts, and average records per block. Inode-rooted btrees receive special handling because inode-root geometry can differ from regular blocks.
- Bulk loading initializes cursor height from computed geometry, loads leaf blocks left-to-right from `get_records`, remembers the leftmost child pointer, then builds each internal level by reading child blocks, copying child keys and pointers, and following right siblings.
- Block preparation either allocates an inode root in `if_broot` with `iroot_size` or claims a preallocated block with `claim_block`, initializes it, links left/right siblings, drops the previous buffer to a delayed-write list, and returns the new block to the caller.
- Finalization records fake-root root/height/block count, submits the delayed-write list, cancels any remaining buffers on error, and releases the current buffer.

## Dependencies
- Depends on `xfs_btree.h` for generic cursor operations, block initialization, key/pointer addressing, sibling management, and inode-root detection.
- Depends on `xfs_btree_staging.h` for fake-root and bulk-load callback types.
- Uses buffer delayed-write APIs such as `xfs_buf_delwri_queue_here`, `xfs_buf_delwri_submit`, and `xfs_buf_delwri_cancel`.
- Requires caller-provided callbacks in `struct xfs_btree_bload`: sorted record supply, preallocated block claiming, and inode-root sizing when applicable.
- Uses tracepoints to expose staging commits, geometry decisions, and loaded blocks.

## Integration Points
- Online repair and rebuild code can construct fake roots, create type-specific staging cursors, compute geometry, preallocate exactly `bbl->nr_blocks`, call `xfs_btree_bload`, log the new root through type-specific code, and commit the fake root.
- The generic btree engine recognizes `XFS_BTREE_STAGING` and fake roots for root pointer initialization and blocks regular allocation/free modification paths.
- Inode-rooted btrees integrate through `xfs_btree_at_iroot`, `xfs_btree_ifork_ptr`, `if_broot`, and `XFS_STAGING_FORK`.
- AG-rooted btrees use `xbtree_afakeroot` fields to communicate root block, height, and block count back to caller-specific commit logic.

## Risks
- `get_records` must return records in strict sort order and must make forward progress; returning zero repeatedly would stall the leaf-loading loop.
- `claim_block` must draw from a preallocated reservation because the loader is designed to avoid ENOSPC after construction has started.
- Slack and geometry math must not underfill below minrecs or overflow maxrecs; this file contains guards but depends on accurate `get_minrecs`, `get_maxrecs`, and `get_dmaxrecs` callbacks.
- Staging cursors must remain private to the bulk loader; regular btree modification APIs are not supported while `XFS_BTREE_STAGING` is set.
- Inode-root bulk loading has an extra hazard because the root may be an in-core fork allocation rather than a buffer, and `iroot_size` must match the chosen geometry.
- Error cleanup must cancel delayed-write buffers and release the current buffer to avoid leaked or partially submitted metadata.

## Test and Build Signals
- Assertions enforce cursor type, transaction absence during staging, staging presence during geometry/load, non-null claimed block pointers, and post-submit empty buffer lists.
- Error paths include callback failures, block read/get failures, delayed-write submit failures, and `-EOVERFLOW` if computed height exceeds `bc_maxlevels`.
- Tracepoints for geometry and block loading are useful runtime signals for validating expected tree shape and population.
- Deterministic geometry computation gives a clear test surface for record counts, slack settings, inode-root capacity, and max-level boundaries.
