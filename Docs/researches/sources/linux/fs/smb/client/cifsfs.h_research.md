# Research: sources/linux/fs/smb/client/cifsfs.h

## Purpose

`cifsfs.h` declares the CIFS/SMB VFS-facing API and operation tables used across the client. It provides inode number conversion helpers, dentry timestamp helpers, file system type declarations, inode/file/dentry operation externs, core VFS method prototypes, xattr integration, mount entry points, temporary-name constants, and the client version string.

## Important APIs/Data Structures

- `ROOT_I` marks the root inode number used by the client.
- `cifs_uniqueid_to_ino_t()` converts 64-bit server file IDs into `ino_t`, hashing down on 32-bit architectures.
- `cifs_set_time()` and `cifs_get_time()` store/retrieve revalidation timestamps through `dentry->d_fsdata`.
- Externs for `cifs_fs_type`, `smb3_fs_type`, `cifs_addr_ops`, `cifs_addr_ops_smallbuf`, inode operation tables, file operation tables, dentry operation tables, xattr handlers, and optional export operations.
- VFS method prototypes cover create/open/tmpfile/lookup/unlink/link/mknod/mkdir/rmdir/rename, revalidation, getattr/setattr, fiemap, IO, locks, fsync/flush, mmap preparation, readdir, symlinks, ioctl, copychunk, and mount.
- Defines `CIFS_TMPNAME_PREFIX`, `CIFS_SILLYNAME_PREFIX`, and their fixed inline dentry-name lengths.
- Version macros: `SMB3_PRODUCT_BUILD` and `CIFS_VERSION`.

## Control Flow

This header contains only small inline helpers. Runtime control flow is provided by functions declared here and implemented in `cifsfs.c`, `dir.c`, `file.c`, `inode.c`, `link.c`, `readdir.c`, `ioctl.c`, `xattr.c`, and related files.

## Dependencies

- Includes Linux hash and dcache headers.
- Depends on VFS types such as `struct inode`, `struct dentry`, `struct file`, `struct file_operations`, `struct inode_operations`, `struct address_space_operations`, `struct netfs_request_ops`, and `struct export_operations`.
- Conditional xattr/export declarations depend on `CONFIG_CIFS_XATTR` and `CONFIG_CIFS_NFSD_EXPORT`.

## Integration Points

- `cifsfs.c` defines most operation tables declared here and uses the version macro for `MODULE_VERSION`.
- Other client implementation files include this header to bind their functions into operation tables.
- The xattr fallback macros make `.listxattr` and `.s_xattr` safely compile out when xattr support is disabled.
- The mount helper `cifs_smb3_do_mount()` is called from fs-context code to create a VFS dentry root.

## Risks

- `cifs_uniqueid_to_ino_t()` intentionally hashes on 32-bit inode architectures; collisions are possible and must be handled by higher-level inode collision logic.
- `dentry->d_fsdata` is used as an integer timestamp storage slot; code must not assign incompatible data to CIFS dentries.
- Operation table signatures must stay synchronized with current VFS APIs.
- Version macros require coordinated updates as the comment states.

## Test/Build Signals

- Compiles transitively through CIFS client source files that include this header.
- Signature drift is caught by compile failures in operation table initializers.
- Runtime signals include inode-number stability tests, dentry revalidation behavior, xattr enabled/disabled builds, and mount/version reporting.
