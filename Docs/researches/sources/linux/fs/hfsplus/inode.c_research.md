# Research: sources/linux/fs/hfsplus/inode.c

## Purpose
Implements HFS+ inode behavior: page-cache address-space operations, file open/release, setattr/getattr, fsync, new/delete inode bookkeeping, catalog-record import/export, fork metadata import/export, and Linux file-attribute mapping.

## Important APIs/Data Structures
Exports `hfsplus_aops`, `hfsplus_btree_aops`, and `hfsplus_dentry_operations`. Important functions are `hfsplus_write_begin()`, `hfsplus_getattr()`, `hfsplus_file_fsync()`, `hfsplus_new_inode()`, `hfsplus_delete_inode()`, `hfsplus_inode_read_fork()`, `hfsplus_inode_write_fork()`, `hfsplus_cat_read_inode()`, `hfsplus_cat_write_inode()`, `hfsplus_fileattr_get()`, and `hfsplus_fileattr_set()`. The code heavily uses `struct hfsplus_inode_info`, `struct hfsplus_sb_info`, `hfsplus_cat_entry`, `hfsplus_fork_raw`, and `hfs_find_data`.

## Control Flow
Page-cache reads/writes route through block helpers and `hfsplus_get_block()`. Failed extending writes call `hfsplus_write_failed()` to truncate speculative blocks. B-tree metadata mappings additionally use `hfsplus_release_folio()` to evict cached bnodes only when their refcounts permit it.

File open handles resource-fork redirection and increments the real inode open count. Release decrements it, truncates pending allocation when the last opener exits, and removes hidden-directory catalog entries for dead unlinked files. `hfsplus_setattr()` validates attributes, expands or truncates file size, updates times, and dirties the inode.

`hfsplus_file_fsync()` writes user data, syncs inode metadata into catalog/extents/attributes/allocation trees, prepares the volume header, commits the superblock, and issues a block-device flush unless barriers are disabled. Catalog read/write flows translate between HFS+ catalog folder/file records and Linux inode mode, timestamps, flags, link count, forks, and special-device state.

## Dependencies
Depends on VFS/page-cache helpers, mpage/block I/O helpers, direct I/O, credential/idmapping helpers, file-attribute APIs, HFS+ extents/catalog/B-tree helpers declared in `hfsplus_fs.h`, and xattr hooks from `xattr.h`.

## Integration Points
`super.c` calls `hfsplus_cat_read_inode()` from `hfsplus_iget()` and `hfsplus_cat_write_inode()` or fork-writing helpers during inode writeback. `super.c` also uses `hfsplus_aops` and `hfsplus_btree_aops` for system metadata inodes. `ioctl.c` is reachable from `hfsplus_file_operations.unlocked_ioctl`. `unicode.c` is integrated through `hfsplus_dentry_operations`.

## Risks
Resource-fork handling is subtle because resource-fork inodes redirect to their owning data inode for open counts and catalog writes. Dirty-bit coordination in fsync must match the tree actually modified; otherwise metadata can remain unwritten. `hfsplus_release_folio()` manipulates the bnode hash under spinlock and must not free referenced nodes. Catalog entry length checks protect against malformed disk records, but incorrect length or type handling returns `-EIO` and can prevent inode construction.

## Test/Build Signals
Build signals include successful resolution of VFS operation tables and HFS+ helper prototypes. Runtime signals include file read/write/truncate, direct I/O error cleanup, fsync durability across catalog/extents/allocation metadata, correct stat birth time and immutable/append/nodump attributes, and mounting images with regular files, directories, symlinks, special files, and resource forks.
