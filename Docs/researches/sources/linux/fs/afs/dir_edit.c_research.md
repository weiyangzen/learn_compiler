# Research: sources/linux/fs/afs/dir_edit.c

## Purpose
`dir_edit.c` mutates the locally cached AFS directory image after successful server-side create, mkdir, symlink, link, unlink, rmdir, and rename operations. Its goal is to avoid downloading the whole directory again when the returned data version proves the local edit is safe.

## Important APIs and data structures
- `afs_edit_dir_add()` inserts a dirent into the directory blob and hash table.
- `afs_edit_dir_remove()` removes a dirent and repairs the hash chain.
- `afs_edit_dir_update()` updates an existing dirent FID, mainly for rename exchange and `..`.
- `afs_mkdir_init_dir()` initializes a new directory with `.` and `..`.
- `struct afs_dir_iter`, `union afs_xdr_dir_block`, and `union afs_xdr_dirent` represent cached directory traversal and on-wire directory block layout.
- Bitmap helpers find, set, and clear contiguous slots in the 64-slot AFS directory block.

## Control flow
Add first checks that the cached directory size is block-aligned and bounded. It maps block 0, computes the number of slots from the name length, scans allocation counters and bitmaps for space, initializes a new block if needed, writes the dirent, updates the bitmap/allocation counter/hash head, increments the inode version, and marks the inode dirty.

Remove initializes a hash iterator, finds the entry with `afs_dir_search_bucket()`, clears the relevant bitmap slots and dirent bytes, increments the allocation counter, then patches either the hash-table head or the previous dirent's `hash_next`. Update linearly scans directory blocks for a named entry and replaces its vnode/unique fields. `afs_mkdir_init_dir()` creates block 0 metadata and the two mandatory entries, then marks the directory valid and read.

## Dependencies
This file depends on `internal.h` and `xdr_fs.h` for directory constants, vnode state, invalidation reasons, tracepoints, and XDR structures. It calls `afs_dir_calc_slots()`, `afs_dir_hash_name()`, `afs_dir_find_block()`, `afs_dir_search_bucket()`, `afs_set_i_size()`, `afs_invalidate_dir()`, and `netfs_single_mark_inode_dirty()`.

## Integration points
The operation callbacks in `dir.c` and `dir_silly.c` call these routines after successful RPCs and only while holding `dvnode->validate_lock` for write. `afs_mkdir_init_dir()` is called when a newly created inode is a directory. Directory writeback later persists the modified folio queue through the directory address-space operation.

## Risks
The local edit is only valid while `AFS_VNODE_DIR_VALID` remains set and the server data version matches the expected value. Any bitmap/hash-chain inconsistency can make future lookups wrong, so remove verifies that the previous chain pointer matches the removed entry. Add has a TODO around maintaining `hash_next`, but currently inserts at the bucket head. Oversized, unaligned, or overfull directories are invalidated rather than patched.

## Test/build signals
Build should resolve the exported edit helpers from `dir.c` and `dir_silly.c`. Runtime signals include trace events for add/remove/update reasons, dirty directory inodes after edits, correct local lookup of freshly created names without a reread, correct disappearance after unlink/rmdir/rename, and invalidation traces when size, block lookup, or hash-chain assumptions fail.
