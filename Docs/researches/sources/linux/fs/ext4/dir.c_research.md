# Research: sources/linux/fs/ext4/dir.c

## Purpose
This file implements ext4 directory file operations, including linear directory iteration, indexed htree directory iteration, directory entry validation, encrypted filename presentation, seek position conversion for hash-based directories, and per-open directory private state.

## Important APIs and Data Structures
- `__ext4_check_dir_entry()` validates ext4 directory records for length, alignment, block bounds, checksum-tail spacing, inode number bounds, and invalid final `"."` entries.
- `ext4_readdir()` is the main `iterate_shared` implementation for linear, inline, encrypted, and fallback htree directories.
- Hash position helpers `hash2pos()`, `pos2maj_hash()`, `pos2min_hash()`, and `ext4_get_htree_eof()` encode directory hash state into `f_pos`.
- `struct fname` stores htree entries in a red-black tree keyed by major/minor hash, with a linked list for hash collisions.
- `ext4_htree_store_dirent()`, `call_filldir()`, and `ext4_dx_readdir()` implement indexed-directory readout in hash order.
- `ext4_check_all_de()` validates all directory entries in a buffer.
- `ext4_dir_operations` publishes open, llseek, iterate, ioctl, fsync, release, and lease operations.

## Control Flow
Opening a directory allocates `struct dir_private_info`. Readdir first prepares fscrypt, uses htree iteration for indexed directories when possible, falls back to linear reading on recoverable bad dx state, and handles inline directories before block-backed scanning. Linear scanning maps logical directory blocks, performs readahead, reads buffers, verifies directory block checksums, adjusts offsets if inode version changed, validates each entry, decrypts names when needed, emits entries, and relaxes shared directory locks between blocks.

For htree directories, `ext4_dx_readdir()` initializes hash-position state, reuses cached rb-tree entries until exhausted or invalidated by inode version changes, fills the tree through `ext4_htree_fill_tree()`, emits hash-collision chains through `call_filldir()`, and advances to the next hash range until EOF.

## Dependencies
The file depends on VFS directory iteration, ext4 block mapping and read helpers, inline-data directory support, metadata checksums, fscrypt, casefold-aware name handling, rbtrees, inode versioning, file readahead, and ext4 ioctl/fsync functions.

## Integration Points
`ext4_dir_operations` is assigned to directory inodes. Name lookup and htree code feed `ext4_htree_store_dirent()` while building ordered read results. Encryption helpers from `crypto.c` and fscrypt are used to present user-visible names. Directory checksum helpers and ext4 error reporting integrate corruption detection with filesystem error policy.

## Risks
Directory iteration combines mutable on-disk data with persistent `f_pos`; inode version checks are needed to avoid resuming at stale dirents after modification. Htree `f_pos` encodes hashes rather than byte offsets, so 32-bit compatibility behavior must remain stable. Encrypted and casefolded directories require correct hash and name conversion or userspace can see missing or duplicated entries. Corruption handling skips bad blocks but must not loop forever.

## Test and Build Signals
Core ext4 build covers this file, with compat ioctl coverage under `CONFIG_COMPAT`. Runtime tests should cover linear and indexed directories, large hash-collision-prone directories, seekdir/telldir on 32-bit and 64-bit APIs, encrypted readdir, inline directories, metadata checksum failures, directory mutation during iteration, and `fsck` validation after directory operations.
