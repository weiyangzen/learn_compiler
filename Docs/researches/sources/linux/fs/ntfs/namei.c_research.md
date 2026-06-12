# Research: sources/linux/fs/ntfs/namei.c

## Purpose
`namei.c` implements NTFS VFS directory inode operations and NFS export helpers. It handles lookup, create, mkdir, unlink, rmdir, rename, symlink, mknod, hard link, parent lookup, and file-handle resolution while translating between Linux dentries and NTFS FILE_NAME/index metadata.

## Important APIs/Data Structures
- `ntfs_lookup()` resolves dentries through Unicode conversion, `ntfs_lookup_inode_by_name()`, `ntfs_iget()`, and case-insensitive alias handling with `d_add_ci()`.
- `__ntfs_create()` allocates an MFT record, initializes VFS and NTFS inode fields, adds standard/security/data/index/reparse/EA/file-name attributes, and inserts a directory index entry.
- `ntfs_delete()` removes a name from a directory index and inode FILE_NAME attributes, updates link counts, and triggers reparse/object-id index cleanup when the last link disappears.
- `__ntfs_link()` creates additional FILE_NAME attributes and directory index entries.
- `ntfs_rename()` composes link and delete operations with rollback attempts.
- `ntfs_dir_inode_ops` and `ntfs_export_ops` publish the VFS operation tables.

Important structures include `struct dentry`, `struct inode`, `struct ntfs_inode`, `struct mft_record`, `struct file_name_attr`, `struct standard_information`, ACL/security descriptor structures, and NTFS index search contexts.

## Control Flow
Lookup converts the requested name to UTF-16, searches the directory index, loads the target inode, validates the MFT sequence number, and handles exact WIN32/POSIX matches, case-only aliases, and DOS short-name matches. Short-name matches require mapping the target MFT record and finding the corresponding WIN32 name.

Create paths reject invalid Windows names, set the volume dirty, allocate an MFT record, initialize ownership/timestamps/ACLs/security descriptor, add directory index roots for directories or unnamed data for files, create WSL reparse data for symlinks and special files, write Linux EA metadata, add FILE_NAME metadata, index the filename in the parent, and instantiate the dentry.

Delete paths find matching FILE_NAME attributes, remove paired DOS/WIN32 names when necessary, check directory emptiness or hard-link eligibility, remove index entries and attributes, decrement link counts, and mark the inode being deleted when the record link count reaches zero. Rename deletes any destination, links the old inode under the new name, then deletes the old name, attempting rollback if final deletion fails.

## Dependencies
This file depends on `ntfs.h`, `time.h`, `index.h`, `reparse.h`, `object_id.h`, and `ea.h`. It relies on MFT mapping/allocation, attribute add/remove/search, index add/remove/lookup, NLS conversion, ACL hooks, Linux dcache helpers, and exportfs helpers.

## Integration Points
The VFS uses `ntfs_dir_inode_ops` for normal filesystem namespace operations. Reparse and object ID modules are called during creation and final deletion. MFT and index modules provide the durable metadata changes. Exportfs uses `ntfs_export_ops` for NFS file handles and parent recovery.

## Risks
High-risk areas are rollback after partially completed create/rename/link operations, correct paired handling of DOS and WIN32 names, lock ordering across child and parent MFT locks, stale MFT references during lookup, and ensuring the volume is marked dirty before metadata changes. Some error paths intentionally log that metadata may be inconsistent and require chkdsk.

## Test/Build Signals
Build signals include VFS operation signature compatibility. Runtime signals should cover case-insensitive lookup, DOS short-name lookup, invalid Windows names, create/unlink/rmdir/rename/link/symlink/mknod, hard-linked directories, WSL special files, NFS export parent lookup, and metadata consistency after forced failures.
