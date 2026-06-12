# Research: sources/linux/fs/xfs/xfs_handle.h

## Purpose
This header declares XFS handle, attribute-by-handle, and parent-pointer ioctl helper functions.

## Important APIs and Data Structures
- Handle APIs: `xfs_find_handle`, `xfs_open_by_handle`, `xfs_readlink_by_handle`, and `xfs_handle_to_dentry`.
- Attribute APIs: `xfs_attrlist_by_handle`, `xfs_attrmulti_by_handle`, `xfs_ioc_attrmulti_one`, and `xfs_ioc_attr_list`.
- Parent APIs: `xfs_ioc_getparents` and `xfs_ioc_getparents_by_handle`.

## Control Flow
The header has no executable flow. It defines the callable surface used by ioctl dispatch and shared XFS code. Implementations copy and validate userspace handle requests, resolve handles to dentries or inodes, and perform the requested operation.

## Dependencies
The prototypes depend on VFS `struct file`, `struct inode`, `struct dentry`, XFS ioctl structs, XFS inode type, attr-list cursor type, and user pointer annotations.

## Integration Points
`xfs_ioctl.c` includes this header to dispatch legacy handle ioctls and parent-pointer operations. Attribute and parent-pointer code use these declarations to share helper paths between direct-file and by-handle variants.

## Risks
Most functions take userspace pointers and are security-sensitive. Callers should rely on implementation-level capability checks and must pass the parent file/mount context correctly for by-handle operations.

## Test and Build Signals
Build tests should confirm ioctl dispatch signatures match these declarations. Functional coverage should include capability failure, invalid handle length, and successful by-handle attr and parent operations.
