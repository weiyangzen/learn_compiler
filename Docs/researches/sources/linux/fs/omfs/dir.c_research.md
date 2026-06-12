# Research: sources/linux/fs/omfs/dir.c

## Purpose
This file implements OMFS directory operations: name hashing, lookup, create, mkdir, unlink/rmdir, rename, empty directory initialization, directory iteration, and hash-chain validation.

## Important APIs and Data Structures
- Exported operations: `omfs_dir_inops`, `omfs_dir_operations`, `omfs_make_empty()`, and `omfs_is_bad()`.
- `omfs_hash()` computes a case-folding XOR hash and maps names into directory buckets.
- Directory bucket heads start at `OMFS_DIR_START`; each bucket stores a big-endian block number for a sibling chain.
- Each directory entry is the target inode's on-disk `struct omfs_inode`, using `i_name`, `i_sibling`, `i_parent`, and `i_head.h_self`.
- `ctx->pos` in `omfs_readdir()` encodes the bucket in high bits and the in-bucket chain index in low 20 bits.

## Control Flow
- `omfs_lookup()` rejects too-long names, finds the hash bucket, scans the sibling chain, and returns an inode via `omfs_iget()` if found.
- Creation uses `omfs_add_node()`: allocate a new inode, initialize its on-disk directory or extent table with `omfs_make_empty()`, link it into the parent hash bucket with `omfs_add_link()`, and instantiate the dentry.
- `omfs_add_link()` prepends the new inode to the selected bucket chain, then writes the new inode's name, sibling pointer, and parent pointer.
- Removal checks directory emptiness for rmdir, unlinks the matching chain entry through `omfs_delete_entry()`, clears the target link count, and marks parent/child dirty.
- Rename optionally removes the destination, deletes the old hash-chain entry first, then inserts the old inode into the new parent/name chain.
- Readdir emits dot entries, decodes the saved bucket/index from `ctx->pos`, then walks buckets and sibling chains through `omfs_fill_chain()`.

## Dependencies
- VFS inode, dentry, directory context, and file operation interfaces.
- Buffer-head reads/writes via `omfs_bread()`, `mark_buffer_dirty()`, and `brelse()`.
- OMFS shared definitions for on-disk layout, name length, directory starts, and inode loading/allocation.
- Linux ctype `tolower()` for hash calculation.

## Integration Points
- `inode.c` installs `omfs_dir_inops` and `omfs_dir_operations` for directories in both new and loaded inodes.
- `file.c` supplies `omfs_make_empty_table()` for non-directory initialization inside `omfs_make_empty()`.
- Bitmap and inode cleanup paths eventually reclaim blocks after directory unlink/rmdir drops link counts.

## Risks
- `omfs_dir_is_empty()` appears suspicious: it returns `*ptr != ~0` and may dereference one element beyond the bucket array when all buckets are empty. The caller uses `!omfs_dir_is_empty()` to reject rmdir, so the naming and logic deserve focused testing.
- Hash chains are singly linked and name lookup uses `strncmp()` with the requested length; malformed names without expected termination can be ambiguous if on-disk state is corrupt.
- Directory updates are multi-step and not journaled. A crash between bucket-head update and child inode update can leave inconsistent chains.
- `omfs_delete_entry()` maps many read failures to `-ENOMEM`, even when I/O failure may be more accurate.
- Readdir position packing limits the in-chain index to 20 bits and rejects positions whose upper 32 bits are set.

## Test and Build Signals
- Build validates VFS operation signatures for the current kernel.
- Runtime tests should cover create, lookup, mkdir, unlink, rmdir empty/non-empty, rename within and across directories, hash collisions, long-name rejection, and readdir resume positions.
- Corrupt-image tests should exercise bad `h_self`, out-of-range sibling pointers, and malformed bucket chains to verify `omfs_is_bad()` stops traversal.
