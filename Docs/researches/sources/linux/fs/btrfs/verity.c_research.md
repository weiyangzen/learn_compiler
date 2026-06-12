# Research: sources/linux/fs/btrfs/verity.c

## Purpose

`verity.c` implements Btrfs support for the VFS fs-verity operations. It stores fs-verity descriptors and Merkle tree bytes as dedicated Btrfs items in the inode's filesystem tree instead of extending file data past EOF. For page-cache integration, Merkle pages are cached at synthetic offsets beyond the file size.

The file handles enabling verity, rolling back failed enable attempts, reading descriptors, reading and caching Merkle tree pages, and writing Merkle tree blocks.

## Important APIs and Data Structures

- `btrfs_verityops` is the exported `struct fsverity_operations` implementation.
- `merkle_file_pos()` computes the synthetic page-cache offset for Merkle tree pages by rounding `i_size` up to 64 KiB and checking `s_maxbytes`.
- `btrfs_drop_verity_items()` removes all descriptor and Merkle items for an inode.
- `write_key_bytes()` writes arbitrary bytes into consecutive Btrfs items of up to 2 KiB each.
- `read_key_bytes()` reads consecutive Btrfs items into a buffer or folio, or counts item bytes when `dest` is `NULL`.
- `btrfs_begin_enable_verity()` prepares enabling by rejecting encrypted files, dropping stale verity items, adding an orphan item, and setting `BTRFS_INODE_VERITY_IN_PROGRESS`.
- `btrfs_end_enable_verity()` finalizes with `finish_verity()` or rolls back with `rollback_verity()`.
- `btrfs_get_verity_descriptor()` returns the descriptor size or descriptor contents.
- `btrfs_read_merkle_tree_page()` reads one Merkle page from Btrfs items into the inode page cache.
- `btrfs_write_merkle_tree_block()` writes Merkle bytes during enable.

On disk, descriptor data uses `BTRFS_VERITY_DESC_ITEM_KEY`; offset `0` stores `struct btrfs_verity_descriptor_item`, and offsets starting at `1` store the opaque fs-verity descriptor. Merkle bytes use `BTRFS_VERITY_MERKLE_ITEM_KEY` starting at offset `0`.

## Control Flow

Enable starts in `btrfs_begin_enable_verity()`. The inode must already be locked. The function rejects encrypted files and concurrent verity enable, drops any stale verity items, starts a transaction, adds an orphan item, and marks verity in progress.

As fs-verity builds the Merkle tree, it calls `btrfs_write_merkle_tree_block()`. This validates that the synthetic cache position plus requested write fits in `s_maxbytes`, then writes the bytes as Merkle items through `write_key_bytes()`.

Enable completion calls `btrfs_end_enable_verity()`. If fs-verity passes a descriptor, `finish_verity()` writes the descriptor metadata item and descriptor bytes, starts a transaction, sets `BTRFS_INODE_RO_VERITY`, syncs inode flags, updates the inode, deletes the verity orphan, clears the in-progress bit, and marks the VERITY ro-compat feature. If the descriptor is `NULL` or finalization fails, `rollback_verity()` truncates cached pages, clears the in-progress bit, drops verity items, clears the verity ro flag, updates the inode, and removes the orphan.

Descriptor reads are two-pass. `btrfs_get_verity_descriptor()` first reads the metadata item, validates reserved fields and size, returns the size for a zero-sized buffer request, or reads descriptor bytes from offset `1` and verifies a full read.

Merkle reads use page cache. `btrfs_read_merkle_tree_page()` maps a Merkle page index to the synthetic post-EOF page-cache index, reuses an uptodate folio if present, allocates and inserts a new folio otherwise, reads the Merkle item bytes through `read_key_bytes()`, zero-fills short pages, marks the folio uptodate, and returns the requested page.

Dropping verity items walks backward through all items for one key type and inode, deleting one item per small transaction until no matching key remains.

## Dependencies

The file includes fs, slab, rwsem, xattr, security, POSIX ACL xattr, inode versioning, fs-verity, scheduler/mm, and Btrfs headers for messages, ctree, Btrfs inode, transactions, locking, fs state, accessors, ioctl definitions, verity declarations, and orphan handling. It depends on Btrfs path search/insert/delete/truncate helpers, extent-buffer IO, transaction APIs, inode flag synchronization, orphan item management, page-cache/folio APIs, and fs-verity operation callbacks.

## Integration Points

- VFS fs-verity calls enter through `btrfs_verityops`.
- Btrfs inode state integrates through `BTRFS_INODE_VERITY_IN_PROGRESS`, `BTRFS_INODE_RO_VERITY`, `btrfs_sync_inode_flags_to_i_flags()`, and `btrfs_update_inode()`.
- Transaction/orphan integration protects lengthy enable operations so incomplete Merkle/descriptor items can be cleaned after failure or crash.
- Item storage integrates with the filesystem tree under the target inode objectid and verity-specific key types.
- Page-cache integration lets fs-verity cache Merkle tree pages in the file mapping at offsets beyond EOF without exposing those bytes as normal file data.
- Feature flag integration uses `btrfs_set_fs_compat_ro(root->fs_info, VERITY)` after successful enable.

## Risks

- Verity enable can write large Merkle trees. The orphan and rollback logic is essential; failures in rollback become filesystem-level errors.
- Synthetic Merkle page offsets must avoid overflow and stay beyond EOF. `merkle_file_pos()` and subsequent `s_maxbytes` checks protect that boundary.
- `read_key_bytes()` permits short reads, but descriptor reads require an exact descriptor length. Incorrect item sequencing can return `-EIO`.
- `write_key_bytes()` writes in multiple small transactions. Partial writes must be handled by rollback and item dropping.
- Encrypted inodes are rejected because verity items are not encrypted by this implementation.
- Folio insertion races are handled with `-EEXIST` retry; changing this can create duplicate page-cache state or stale reads.
- Descriptor metadata reserved fields and size are corruption-sensitive and return `-EUCLEAN` when invalid.

## Test/Build Signals

- Build coverage should include `CONFIG_FS_VERITY=y`; the header supplies stubs when it is disabled.
- Functional tests should enable verity on regular Btrfs files, read descriptors, verify Merkle page reads, and confirm `FS_VERITY_FL`/Btrfs ro flags are visible after completion.
- Error-path tests should inject failures during Merkle write, descriptor write, inode update, orphan deletion, and transaction start to verify rollback or filesystem error handling.
- Boundary tests should cover very large `i_size` values near `s_maxbytes`, short Merkle reads requiring zero-fill, and descriptor buffers that are too small.
- Negative tests should confirm encrypted files return `-EOPNOTSUPP`, concurrent enable returns `-EBUSY`, malformed descriptor items return `-EUCLEAN`, and truncated descriptor reads return `-EIO`.
- Runtime signals include orphan cleanup behavior, verity item absence after rollback, page-cache uptodate state, and ro-compat VERITY feature setting after success.
