# Research: sources/linux/fs/xfs/libxfs/xfs_btree_staging.h

## Purpose
`xfs_btree_staging.h` declares the fake-root structures and bulk-loading API used to build replacement XFS btrees with staging cursors. It is the contract between type-specific repair/rebuild code and the generic staging implementation in `xfs_btree_staging.c`.

## Important APIs and Data Structures
- `struct xbtree_afakeroot` stores an AG-rooted staged tree's root AG block, height, and block count.
- `xfs_btree_stage_afakeroot` and `xfs_btree_commit_afakeroot` expose cursor transitions for AG-rooted staging.
- `struct xbtree_ifakeroot` stores an inode-rooted staged tree's fake ifork, block count, height, and available fork size.
- `xfs_btree_stage_ifakeroot` and `xfs_btree_commit_ifakeroot` expose cursor transitions for inode-rooted staging.
- `xfs_btree_bload_get_records_fn` supplies sorted records to leaf blocks.
- `xfs_btree_bload_claim_block_fn` claims each preallocated block needed for the new btree.
- `xfs_btree_bload_iroot_size_fn` reports in-core inode-root size for inode-rooted btrees.
- `struct xfs_btree_bload` carries callbacks, record count, leaf/node slack policy, computed block count and height, delayed-write flush threshold, and dirty-buffer count.
- `xfs_btree_bload_compute_geometry` and `xfs_btree_bload` are the public bulk-load entry points.

## Control Flow
- A caller initializes a fake root, creates a type-specific cursor, and stages it with the appropriate stage function.
- The caller fills `struct xfs_btree_bload` with callbacks and slack policy, then calls `xfs_btree_bload_compute_geometry` to learn the required height and block count.
- After preallocating the reported blocks, the caller invokes `xfs_btree_bload`, which repeatedly calls `claim_block`, `get_records`, and possibly `iroot_size`.
- The caller then performs type-specific root logging and calls the matching commit function to turn the staging cursor into a regular cursor.

## Dependencies
- Uses `struct xfs_btree_cur`, `struct xfs_btree_block`, `union xfs_btree_ptr`, `struct xfs_trans`, `struct xfs_buf`, and `struct xfs_ifork` from the XFS btree, transaction, buffer, and inode-fork layers.
- Depends on generic btree geometry callbacks through the staged cursor's `bc_ops`.
- Requires sorted record iteration and preallocation management from higher-level rebuild code.

## Integration Points
- Type-specific btree rebuild functions should wrap the generic stage/commit calls with their own root logging and allocation policies.
- Online repair code can use the fake-root block count fields to account for new btree blocks before swapping roots and freeing old blocks.
- Inode-rooted rebuilds must provide `if_fork`, `if_fork_size`, and `iroot_size`; AG-rooted rebuilds rely on the resulting `af_root`.
- The generic btree implementation checks `XFS_BTREE_STAGING` and fake-root cursor fields declared in `xfs_btree.h`.

## Risks
- The header contract requires preallocating all blocks before load; violating that can expose mid-load allocation failures the design is meant to avoid.
- `leaf_slack` and `node_slack` directly affect tree density and geometry, so caller-provided values can change block count and root height.
- `get_records` must honor sorted order and report the number loaded accurately; the loader relies on callback progress.
- Fake roots are not primary metadata until committed, so callers must sequence root logging, commit, and old-tree cleanup carefully.

## Test and Build Signals
- Prototype matching between this header and `xfs_btree_staging.c` is the main build signal.
- Unit-style tests can target `xfs_btree_bload_compute_geometry` through controlled cursor ops and `struct xfs_btree_bload` settings.
- Runtime tests can assert that the final fake-root level and block counters match `btree_height` and `nr_blocks` after `xfs_btree_bload`.
