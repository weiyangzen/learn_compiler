# Research: sources/linux/fs/hfs/attr.c

## Purpose
`attr.c` exposes classic HFS Finder metadata through Linux extended attributes. It maps `hfs.creator` and `hfs.type` xattrs to the four-byte `fdCreator` and `fdType` fields in catalog file records.

## Important APIs/data structures
The file defines `enum hfs_xattr_type` with `HFS_TYPE` and `HFS_CREATOR`, helper functions `__hfs_setxattr` and `__hfs_getxattr`, VFS xattr handlers `hfs_xattr_get` and `hfs_xattr_set`, and exported handler array `hfs_xattr_handlers`. It uses `struct hfs_find_data`, `hfs_cat_rec`, and `struct hfs_cat_file`.

## Control flow
Set operations reject non-regular files and resource forks, initialize a catalog B-tree search, find the inode's catalog record, read the file record, update either four-byte Finder field when the supplied size is exactly four, and write the record back. Get operations either report length `4` for size-zero probes or read the catalog record and copy the requested four-byte field when the buffer is large enough.

## Dependencies
The file depends on HFS catalog B-tree search helpers (`hfs_find_init`, `hfs_brec_find`, `hfs_find_exit`), bnode read/write, inode private data (`HFS_I`), superblock catalog tree access (`HFS_SB`), and the Linux xattr handler API.

## Integration points
`hfs_xattr_handlers` is consumed by HFS superblock/inode setup so VFS xattr calls reach this file. The handlers let userspace inspect or modify Finder type/creator metadata without directly parsing the HFS catalog.

## Risks
Only regular data-fork inodes are supported; callers attempting directories or resource forks get `-EOPNOTSUPP`. The set path ignores `flags` create/replace semantics and only validates value size. The get path relies on not dereferencing record data during size-zero probes; its structure supports that by returning length without catalog I/O.

## Test/build signals
Build signals include xattr handler signature compatibility. Runtime tests should set/get `hfs.creator` and `hfs.type`, verify exactly four-byte sizing, verify size-zero get reports `4`, and confirm unsupported inode types return `-EOPNOTSUPP`.
