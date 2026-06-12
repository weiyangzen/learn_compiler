# Research: sources/linux/fs/btrfs/dir-item.c

## Purpose
This file implements Btrfs directory item, directory index item, and xattr item manipulation. It handles hash-key lookup, collision storage within a single btree item, insertion of primary directory entries, delayed insertion of secondary directory indexes, name matching, xattr storage, and deletion of one name from a possibly packed item.

## Important APIs and Data Structures
The public APIs are `btrfs_insert_xattr_item()`, `btrfs_insert_dir_item()`, `btrfs_lookup_dir_item()`, `btrfs_check_dir_item_collision()`, `btrfs_lookup_dir_index_item()`, `btrfs_search_dir_index_item()`, `btrfs_lookup_xattr()`, `btrfs_match_dir_item_name()`, and `btrfs_delete_one_dir_name()`. The key data structures are `struct btrfs_dir_item`, `struct btrfs_key`, `struct btrfs_disk_key`, `struct btrfs_path`, `struct fscrypt_str`, and extent-buffer leaf items.

## Control Flow
Insertion computes a CRC32C name hash, creates a `BTRFS_DIR_ITEM_KEY` or `BTRFS_XATTR_ITEM_KEY`, and calls the local `insert_with_overflow()` helper. If a hash item already exists, it rejects exact name duplicates and extends the existing btree item to pack the colliding name. Directory insertion writes the primary name item immediately and, outside the tree root, delegates the secondary `BTRFS_DIR_INDEX_KEY` insertion to delayed inode code. Lookup searches the relevant key and scans packed entries by name. Deletion either removes the whole btree item or memmoves the remaining packed entries and truncates the item.

## Dependencies
The file depends on Btrfs btree search/insert/delete helpers, extent-buffer accessors, transaction handles, disk key conversion, directory item accessors, fscrypt string names, CRC32C hashing, and delayed inode APIs for secondary directory index updates.

## Integration Points
Namespace operations call these helpers when creating, deleting, or looking up directory entries and xattrs. `btrfs_insert_dir_item()` integrates directly with delayed inode code to avoid immediate secondary index insertion. Readdir and directory logging rely on the item layout produced here and in delayed inode flushing.

## Risks
Hash collisions are stored by extending a single item, so collision checks must enforce both exact-name duplicates and leaf capacity. Deleting one name must preserve packed item layout and path slot correctness. Encrypted directories add `BTRFS_FT_ENCRYPTED` to the file type flags, so callers must provide already-transformed `fscrypt_str` names. Tree-root directory insertions intentionally skip the delayed secondary index path.

## Test and Build Signals
Build coverage requires Btrfs accessor, transaction, and delayed-inode helpers. Runtime signals include correct lookup and deletion under name hash collisions, xattr size limit enforcement, encrypted directory entry type flags, delayed dir-index visibility, and no leaf corruption from packed item extension or truncation.
