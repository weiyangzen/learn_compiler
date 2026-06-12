# Research: sources/linux/fs/9p/xattr.h

## Purpose
Declares the 9P xattr interface shared by VFS and ACL code.

## Important APIs/data structures
Declares `v9fs_xattr_handlers`, fid-level get/set APIs, dentry-level get/set APIs, and `v9fs_listxattr`.

## Control flow
The header has no runtime flow; it exposes xattr operations to superblock, ACL, and inode code.

## Dependencies
Depends on Linux xattr types and net/9p fid definitions.

## Integration points
Included by `xattr.c`, `acl.c`, `vfs_super.c`, and inode files that need xattr handlers or ACL storage.

## Risks
Prototype/signature drift with VFS xattr APIs would break integration. The handler array is always declared, so dotl superblock setup can reference it independent of security handler configuration.

## Test/build signals
Build signal is successful compilation of 9P xattr, ACL, and superblock code.
