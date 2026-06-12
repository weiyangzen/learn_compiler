# Research: sources/linux/fs/xfs/libxfs/xfs_ialloc.h

## Purpose

`xfs_ialloc.h` declares the inode allocation, inode free, inode mapping, AGI logging, AGI read, inobt record, and inode geometry setup interfaces implemented by `xfs_ialloc.c`. It is the local contract for on-disk inode allocation state.

## Important APIs/Data Structures

- `XFS_INODE_BIG_CLUSTER_SIZE` defines the default raw inode cluster size used in geometry setup.
- `struct xfs_icluster` reports whether freeing an inode deleted a whole inode record, the first inode of the deleted cluster, and the physically allocated mask for sparse chunks.
- `xfs_make_iptr` returns a `struct xfs_dinode *` within an inode buffer at inode offset `o`.
- Allocation/free APIs: `xfs_dialloc` allocates an inode; `xfs_difree` frees one and may report a deleted cluster.
- Mapping API: `xfs_imap` resolves an inode number to a disk buffer mapping.
- AGI APIs: `xfs_ialloc_log_agi`, `xfs_read_agi`, and `xfs_ialloc_read_agi` log or read the inode allocation header, with optional trylock via `XFS_IALLOC_FLAG_TRYLOCK`.
- Inobt APIs: lookup/get/insert, record conversion, record verification, freecount computation, extent packing checks, and aggregate inode counting.
- Geometry helpers: `xfs_ialloc_cluster_alignment`, `xfs_ialloc_setup_geometry`, `xfs_ialloc_calc_rootino`, and `xfs_ialloc_check_shrink`.

## Control Flow

Callers allocate inodes by passing a transaction pointer and create arguments to `xfs_dialloc`; the implementation may roll the transaction and returns the selected inode number. Freeing uses `xfs_difree` with the caller's transaction and perag to update btrees and AGI counts. Inode reads call `xfs_imap` to derive the containing inode buffer. Metadata code reads AGI through `xfs_ialloc_read_agi`, uses btree cursor helpers from `xfs_ialloc_btree.h`, and logs changed AGI fields through `xfs_ialloc_log_agi`.

## Dependencies

The header forward-declares XFS buffer, dinode, imap, mount, transaction, btree cursor, and perag types. It depends on `xfs_format.h` for inode number, AG number, AG block, inobt record, and AGI bit definitions.

## Integration Points

- `xfs_ialloc.c` implements every non-inline declaration in this header.
- `xfs_ialloc_btree.c` calls `xfs_ialloc_log_agi` while updating btree roots, levels, and block counters.
- Inode cache and iget paths consume `xfs_imap`.
- Scrub, repair, grow/shrink, and fsck-like code use record verification/counting helpers for inode btree validation.

## Risks

- `xfs_make_iptr` depends on a valid buffer and inode offset; misuse can point outside the buffer.
- `xfs_dialloc` accepts a transaction pointer by pointer because it can roll the transaction; callers must use the updated transaction after success or failure handling.
- `xfs_difree` only updates btree/free state; callers remain responsible for incore inode lifecycle.
- Record verification and counting must respect sparse inode semantics to avoid counting holes as allocated inodes.

## Test/Build Signals

- Build signals include all inode allocation, btree, iget, and scrub consumers.
- Runtime signals include correct inode create/unlink behavior, AGI freecount consistency, successful inode buffer mapping, and absence of inobt/finobt sickness after allocation churn.
- Focused tests should include sparse and non-sparse inode filesystems, finobt enabled/disabled, transaction roll during allocation, inode chunk deletion, and untrusted inode lookups.
