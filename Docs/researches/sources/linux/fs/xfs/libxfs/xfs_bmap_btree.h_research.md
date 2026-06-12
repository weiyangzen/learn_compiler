# Research: sources/linux/fs/xfs/libxfs/xfs_bmap_btree.h

## Purpose

`xfs_bmap_btree.h` declares the bmap btree interface and inline layout helpers for XFS inode extent btrees. It defines maximum-level access, exported bmbt conversion/cursor/sizing APIs, and address calculators for records, keys, and pointers in both incore btree blocks and ondisk inode-root blocks.

This header is the narrow contract between the main bmap implementation and the bmbt-specific generic btree implementation.

## Important APIs and Data Structures

- `XFS_BM_MAXLEVELS(mp, w)`: access mount-computed maximum bmap btree depth for a fork.
- `xfs_bmdr_to_bmbt` and `xfs_bmbt_to_bmdr`: convert between ondisk dinode-root and incore btree block representations.
- `xfs_bmbt_disk_set_all`, `xfs_bmbt_disk_get_all`, `xfs_bmbt_disk_get_blockcount`, `xfs_bmbt_disk_get_startoff`: record packing/unpacking API.
- `xfs_bmbt_get_maxrecs`, `xfs_bmdr_maxrecs`, `xfs_bmbt_maxrecs`: record capacity helpers.
- `xfs_bmbt_init_cursor`: create a bmap btree cursor.
- `xfs_bmbt_commit_staged_btree`: install a staged bmbt into an inode fork.
- `xfs_bmbt_change_owner`: change owner metadata for btree blocks.
- `xfs_bmbt_calc_size`, `xfs_bmbt_maxlevels_ondisk`: btree size/depth helpers.
- `xfs_bmbt_init_cur_cache` and `xfs_bmbt_destroy_cur_cache`: cursor cache lifecycle.
- `xfs_bmap_broot_realloc`: resize an incore inode-root btree block.
- Inline address helpers: `xfs_bmbt_rec_addr`, `xfs_bmbt_key_addr`, `xfs_bmbt_ptr_addr`, `xfs_bmdr_rec_addr`, `xfs_bmdr_key_addr`, `xfs_bmdr_ptr_addr`, and `xfs_bmap_broot_ptr_addr`.
- Space calculators: `xfs_bmap_broot_space_calc`, `xfs_bmap_broot_space`, `xfs_bmdr_space_calc`, and `xfs_bmap_bmdr_space`.

## Control Flow

The header’s inline helpers encode the layout rules used by btree manipulation code. `xfs_bmbt_block_len` selects the btree block header size based on CRC support. Regular bmbt block record/key/pointer helpers compute offsets from that header, with leaf blocks storing records and internal blocks storing keys followed by pointers.

Dinode-root helpers compute addresses after `struct xfs_bmdr_block`, using the compact root layout stored inside an inode fork. `xfs_bmap_broot_ptr_addr` bridges the two by computing the root pointer position when only the root buffer size is known.

Space calculators express the capacity relationship between number of root records and required fork bytes. Bmap code uses these calculations to decide whether the root fits in the inode fork, whether to grow/shrink the incore root, and whether format conversion is needed.

The declared non-inline functions provide operational flow through `xfs_bmap_btree.c`: initialize blocks, encode/decode records, allocate cursors, commit staged btrees, change owners, compute sizes, and manage cursor caches.

## Dependencies

The header forward-declares core types (`xfs_btree_cur`, `xfs_btree_block`, `xfs_mount`, `xfs_inode`, `xfs_trans`, `xbtree_ifakeroot`) and depends on XFS format types such as `xfs_bmbt_rec`, `xfs_bmbt_key`, `xfs_bmbt_ptr_t`, `xfs_bmdr_block`, and endian helpers.

It relies on mount feature helpers (`xfs_has_crc`), btree block header constants, inode fork sizing concepts, and byte-order conversion macros. Implementations in `xfs_bmap_btree.c` connect these declarations to allocation, transaction, btree, rmap, and quota subsystems.

## Integration Points

`xfs_bmap.c` includes this header to convert fork formats, manipulate btree roots, initialize btree cursors, read/write bmbt records, calculate worst-case btree size, and validate maximum levels. Generic btree code calls back through functions declared here via the `xfs_bmbt_ops` table defined in the implementation.

The address and space helpers are integration-critical because both format conversion and root resizing must agree on exact key/pointer placement. Any caller that reads or writes bmbt roots must use these helpers rather than open-coded offsets.

## Risks

- Layout helpers perform pointer arithmetic directly; incorrect index, max-record count, or block length arguments can address the wrong key or pointer array.
- `xfs_bmbt_key_addr` uses the incore btree block layout, while `xfs_bmdr_key_addr` uses the dinode-root layout; mixing them corrupts roots.
- Space calculators must remain consistent with record/key/pointer sizes and CRC header selection.
- Bmbt cursors are not valid for the CoW fork according to the implementation, so callers must use fork-selection helpers carefully.
- Root buffers with zero records are not a valid bmbt representation; callers resizing to zero are expected to switch fork format.

## Test and Build Signals

- Build success validates that declarations match exported definitions in `xfs_bmap_btree.c` and that inline helpers compile against current XFS format structures.
- Runtime checks in the implementation assert btree header magic, CRC state, owner fields, sibling sentinels, root levels, and record counts based on these layout helpers.
- Verifier errors in btree block I/O are the main runtime signal that layout or capacity assumptions have been violated.
- Cursor cache initialization returns `-ENOMEM` on allocation failure; cleanup clears the global cache pointer.
