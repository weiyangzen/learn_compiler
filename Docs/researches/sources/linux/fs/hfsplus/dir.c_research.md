# Research: sources/linux/fs/hfsplus/dir.c

## Purpose
Provides HFS+ VFS directory operations, including lookup, readdir, hardlink creation, unlink, rmdir, symlink, mknod/create/mkdir, rename, ioctl-enabled directory file operations, and release cleanup.

## Important APIs/Data Structures
Exports `hfsplus_dir_inode_operations` and `hfsplus_dir_operations`. Local helpers include `hfsplus_lookup()`, `hfsplus_readdir()`, `hfsplus_link()`, `hfsplus_unlink()`, `hfsplus_rmdir()`, `hfsplus_symlink()`, `hfsplus_mknod()`, and `hfsplus_rename()`. Uses `dentry->d_fsdata` to store catalog CNID, `hfsplus_readdir_data` for iterator stability, and hidden-directory hardlink conventions.

## Control Flow
Lookup builds a catalog key and reads a validated catalog record; hardlink proxy files are resolved through the hidden directory `iNodeN` target. Readdir emits synthetic `.`/`..`, walks catalog records under the parent CNID, converts Unicode names to the mount charset, skips the hidden directory, and stores iterator state if stopped. Mutation operations serialize on `vh_mutex`, create/delete/rename catalog records, maintain link counts and file counts, initialize security xattrs where applicable, and write catalog inodes.

## Dependencies
Uses catalog APIs, B-tree find helpers, Unicode conversion, inode allocation/deletion/writeback, xattr/security initialization, HFS+ ioctl/getattr/fileattr helpers, random ID generation, and VFS dentry helpers.

## Integration Points
Installed on directory inodes by HFS+ inode code outside this subset. It drives catalog, xattr, extent, and MDB changes from user-visible filesystem operations.

## Risks
Hardlink handling is complex: visible link records, hidden inode records, dentry `fsdata`, and inode `linkid` must stay synchronized. Open unlinked files are moved to hidden temp records. Rename pre-removes positive destinations and supports only `RENAME_NOREPLACE`.

## Test/Build Signals
Signals include lookup/readdir across Unicode names, hardlink/link-count behavior, unlink of open files, symlink and special-file creation, xattr security initialization, and rename across directories.
