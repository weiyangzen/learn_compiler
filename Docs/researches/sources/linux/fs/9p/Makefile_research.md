# Research: sources/linux/fs/9p/Makefile

## Purpose
Defines the composite 9P filesystem module/built-in object.

## Important APIs/data structures
`obj-$(CONFIG_9P_FS) := 9p.o` and `9p-objs` lists `vfs_super.o`, `vfs_inode.o`, `vfs_inode_dotl.o`, `vfs_addr.o`, `vfs_file.o`, `vfs_dir.o`, `vfs_dentry.o`, `v9fs.o`, `fid.o`, and `xattr.o`. Conditional additions are `cache.o` and `acl.o`.

## Control flow
Kbuild links all common VFS/session/FID/xattr pieces into `9p.o`; feature configs append cache and ACL implementation objects.

## Dependencies
Depends on Kbuild composite object rules and the config symbols from `Kconfig`.

## Integration points
Coordinates all 9P source files in this work item into one filesystem implementation.

## Risks
Adding declarations without updating the object list can cause link failures. Feature stubs in headers must match whether conditional objects are included.

## Test/build signals
Build signal is successful creation of `9p.o` for `CONFIG_9P_FS`, with optional cache/ACL objects when enabled.
