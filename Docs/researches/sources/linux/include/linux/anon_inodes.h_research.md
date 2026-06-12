# Research: sources/linux/include/linux/anon_inodes.h

## Purpose
This header declares helpers for creating file descriptors or `struct file` objects backed by anonymous inodes. It is used by kernel subsystems that expose file-like handles without a persistent filesystem inode.

## Important APIs and Data Structures
The exported APIs are `anon_inode_getfile()`, `anon_inode_getfile_fmode()`, `anon_inode_create_getfile()`, `anon_inode_getfd()`, and `anon_inode_create_getfd()`. They accept a display name, `file_operations`, private data, file flags, and for the create variants an optional context inode. Forward declarations cover `struct file_operations` and `struct inode`.

## Control Flow
The header has no inline control flow. Callers request a file or fd; the anon-inode implementation allocates and initializes the object with the supplied operations and private pointer. The fmode variant allows explicit file mode control beyond the open flags.

## Dependencies
It includes `linux/types.h` for `fmode_t` and basic kernel types. Actual behavior depends on the VFS anon-inode implementation and the correctness of caller-provided `file_operations`.

## Integration Points
Common integration points include eventfd-like handles, io_uring, perf, KVM, security modules, and other subsystems that need pollable or ioctl-capable fds without a device node. Context inodes can connect the anonymous file to mount/user namespace or LSM context.

## Risks
The caller owns the lifetime rules for `priv` and the operation table. Incorrect flags or missing release callbacks can leak resources. Context inode use must be intentional because it may affect permission, accounting, or security labeling behavior.

## Test and Build Signals
Build signals are VFS users resolving these declarations. Runtime tests should verify fd creation, close/release behavior, poll/ioctl/read/write semantics provided by the caller, and correct error handling when allocation or fd installation fails.
