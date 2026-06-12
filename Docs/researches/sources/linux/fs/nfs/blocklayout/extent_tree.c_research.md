# Research: sources/linux/fs/nfs/blocklayout/extent_tree.c

## Purpose
`extent_tree.c` maintains the pNFS block-layout extent trees used for read-only, read-write, invalid, and hole mappings. It inserts, removes, splits, merges, looks up, marks written ranges, and encodes layoutcommit updates for written invalid extents.

## Important APIs/Data Structures
- Public operations are `ext_tree_insert()`, `ext_tree_lookup()`, `ext_tree_remove()`, `ext_tree_mark_written()`, `ext_tree_prepare_commit()`, and `ext_tree_mark_committed()`.
- `struct pnfs_block_layout` owns two red-black roots, `bl_ext_ro` and `bl_ext_rw`, plus `bl_ext_lock`, `bl_lwb`, and `bl_scsi_layout`.
- `struct pnfs_block_extent` stores file offset, volume offset, length, extent state, commit tag, deviceid reference, and rb/list linkage.
- Extent states drive tree selection: read-write and invalid extents go to `bl_ext_rw`; read-only and none-data extents go to `bl_ext_ro`.
- Commit tags distinguish invalid extents that are `EXTENT_WRITTEN` from those currently `EXTENT_COMMITTING`.

## Control Flow
1. Insertion chooses a tree by state, searches for overlaps, trims or splits the incoming extent around existing coverage, and inserts non-overlapping ranges with merge enabled.
2. Removal searches the starting extent and trims, splits, or erases extents in the requested range. Removed nodes are staged on a temporary list so deviceid references can be dropped after releasing the spinlock.
3. Lookup checks the read-only tree first for non-RW callers, then falls back to the RW tree; it returns a by-value copy of the matching extent.
4. `ext_tree_mark_written()` removes copy-on-write or hole ranges from the RO tree, splits invalid RW extents around the written range, tags fully covered invalid extents as written, merges neighbors, and updates the layout's last-written byte watermark.
5. `ext_tree_prepare_commit()` first tries to encode all written extents into a page-sized layoutupdate buffer. If that overflows, it allocates a larger vmalloc buffer sized from `server->wsize` and encodes as many as fit.
6. `ext_tree_mark_committed()` frees commit buffers and either returns committing extents to `EXTENT_WRITTEN` on error or promotes them to `PNFS_BLOCK_READWRITE_DATA` on success.

## Dependencies
- Linux red-black tree primitives and spinlocks.
- Deviceid reference management through `nfs4_get_deviceid()` and `nfs4_put_deviceid_node()`.
- XDR encoding helpers for block extent and SCSI range layoutcommit payloads.
- `struct nfs4_layoutcommit_args`, `NFS_I(arg->inode)->layout`, and `NFS_SERVER(arg->inode)->wsize`.
- VM/page allocation helpers for layoutupdate storage.
- `trace_bl_ext_tree_prepare_commit()` for commit preparation visibility.

## Integration Points
- The pNFS block layout driver uses this file to maintain its layout extent cache and to generate NFSv4 layoutcommit payloads.
- Commit encode format switches between standard block extents and SCSI ranges using `bl_scsi_layout`.
- Extent trees interact with pNFS deviceid cache lifetime through per-extent device references.
- Written-range marking links writeback completion to later layoutcommit RPCs.

## Risks
- Most tree mutation allocates under a spinlock with `GFP_ATOMIC`; allocation failure can leave a range partially unmodified and returns errors that callers must honor.
- `ext_tree_encode_commit()` uses `be_prev` to compute `lastbyte` when it hits `-ENOSPC`; if the first eligible extent could not fit, `be_prev` would be uninitialized. The intended mitigation is that the fallback buffer is larger, but the code still relies on at least one encoded extent.
- Lookup returns a copy of an extent with a raw device pointer but does not take a deviceid reference; consumers must not outlive the protected layout/device lifecycle.
- Merge and split logic assumes non-overlapping rb-tree invariants. Violations trigger `BUG()` in insertion.
- Error handling in commit failure intentionally just retags extents for retry and notes that stronger handling would help.

## Test/Build Signals
- Build coverage needs pNFS block layout enabled.
- Exercise overlapping inserts, adjacent merge cases, partial removals from left/middle/right, write marking over holes and invalid extents, and layoutcommit buffer overflow fallback.
- Runtime tracing via `trace_bl_ext_tree_prepare_commit()` should show commit result, extent count, last byte, and overflow status.
