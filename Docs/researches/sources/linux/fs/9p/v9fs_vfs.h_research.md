# Research: sources/linux/fs/9p/v9fs_vfs.h

## Purpose
Declares cross-file VFS operations and conversion helpers for the 9P filesystem.

## Important APIs/data structures
Exports operation tables such as file, directory, dentry, address-space, and inode operations, plus helpers including inode construction/refresh, stat conversion, setattr, open flag conversion, blank stat initialization, and file sync/release functions.

## Control flow
The header itself has no runtime flow; it lets protocol-neutral, dotu, and dotl implementation files call each other without duplicating declarations.

## Dependencies
Depends on VFS types, netfs request ops, p9 stat/fid types, and 9P private session/inode definitions.

## Integration points
Used to connect `vfs_super.c`, `vfs_inode.c`, `vfs_inode_dotl.c`, `vfs_file.c`, `vfs_dir.c`, `vfs_addr.c`, and `vfs_dentry.c` into one filesystem.

## Risks
Prototype drift is the main risk because VFS callback signatures change across kernel versions. Missing declarations can hide cross-file integration errors until link time.

## Test/build signals
Build signal is successful compilation of all 9P VFS source files with matching operation table signatures.
