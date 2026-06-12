# Research: sources/linux/fs/ntfs3/inode.c

## Purpose
This file maps NTFS MFT records to Linux inodes and implements inode-level file data, creation, link/unlink, eviction, symlink, and iomap behavior. It parses MFT attributes, selects Linux inode operations, exposes address-space operations, creates new NTFS records, handles resident/nonresident/compressed data reads and writes, and translates NTFS reparse links into Linux link targets.

## Important APIs and Data Structures
Key entry points include `ntfs_iget5()`, `ntfs_set_size()`, `ntfs3_write_inode()`, `ntfs_sync_inode()`, `inode_read_data()`, `ntfs_create_inode()`, `ntfs_link_inode()`, `ntfs_unlink_inode()`, and `ntfs_evict_inode()`. Exported operation tables include `ntfs_link_inode_operations`, `ntfs_aops`, `ntfs_aops_cmpr`, `ntfs_iomap_ops`, and `ntfs_iomap_folio_ops`. Major data structures include `struct ntfs_inode`, `struct mft_inode`, `struct MFT_REC`, `struct ATTRIB`, `struct ATTR_FILE_NAME`, `struct ATTR_STD_INFO5`, `struct REPARSE_DATA_BUFFER`, `struct runs_tree`, and Linux `struct inode`/`struct iomap`.

## Control Flow
`ntfs_iget5()` obtains or creates a cached inode and calls `ntfs_read_mft()` for new ones. The MFT reader initializes the record, validates sequence/use/base-record state, enumerates attributes, loads runlists, sets file type and mode, initializes directory indexes, detects reparse symlinks, and installs the correct inode and address-space operations. Iomap mapping converts byte offsets through NTFS runs into inline, mapped, hole, unwritten, or delayed-allocation mappings; writeback forces delayed allocation before submitting iomap I/O. New inode creation allocates an MFT record, writes standard/name/data/root/reparse/security attributes, inserts the parent directory index entry, saves WSL/ACL metadata, and rolls back MFT, runs, and reparse indexes on failure.

## Dependencies
The file depends on MFT record helpers, attribute enumeration/resizing, runlist unpacking, index APIs, security insertion, reparse index helpers, WSL permission and ACL helpers, NLS conversion, iomap, folio/page-cache APIs, VFS inode/dentry helpers, and low-level run I/O. It also uses mount options for uid/gid, masks, sparse defaults, hidden dot files, immutable system files, and Windows-name handling.

## Integration Points
`namei.c` delegates create, mknod, mkdir, symlink, link, unlink, and rmdir work to this file. File read/write paths use the exported address-space and iomap operation tables. Mount code uses `inode_read_data()` for metadata streams such as `$AttrDef` and `$UpCase`. Directory code relies on initialized `$I30` indexes, and metadata code relies on the parsed `$MFT`, `$Bitmap`, `$Secure`, `$Reparse`, and `$ObjId` inodes.

## Risks
MFT parsing accepts many on-disk structures, so size, resident/nonresident, run offset, and sequence checks are critical. Creation has a long multi-step rollback path spanning MFT allocation, cluster allocation, parent index insertion, ACL/EA updates, and reparse index insertion. Iomap validity depends on correct `i_valid`, delayed-allocation flushing, and resident data lifetime. Symlink and junction translation must bound-check reparse buffers and converted strings.

## Test and Build Signals
Build coverage requires iomap, folio writeback, NTFS3 attribute/index/reparse/security helpers, and optional POSIX ACL support. Runtime signals include mounting and statting system files, reading resident and nonresident files, compressed-file reads, buffered/direct writes, truncate and zeroing, bmap/fiemap, creating files/directories/symlinks/special nodes, hard links, unlink/rmdir rollback, ACL/WSL metadata persistence, and reading Windows symlink, junction, cloud, and user reparse points.
