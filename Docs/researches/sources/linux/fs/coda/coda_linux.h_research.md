# Research: sources/linux/fs/coda/coda_linux.h

## Purpose
This is the main Coda Linux-integration header. It declares Coda operation tables, shared operation functions, translation helpers, and inline conversions between VFS objects and Coda-private structures.

## Important APIs/Data Structures
- Extern operation tables include directory, file, ioctl, dentry, address-space, and symlink operations.
- Shared functions include `coda_open()`, `coda_release()`, `coda_permission()`, `coda_revalidate_inode()`, `coda_getattr()`, and `coda_setattr()`.
- Helper declarations cover fid formatting, control-name detection, attribute conversion, inode type conversion, and flag conversion.
- `ITOC()` maps `struct inode` to `struct coda_inode_info`.
- `coda_i2f()` and `coda_i2s()` access an inode's fid or formatted fid.
- `coda_flag_inode()` sets Coda invalidation flags under the inode-private spinlock.

## Control Flow
Coda source files include this header to wire VFS operation tables to implementation functions and to move between generic VFS objects and Coda state. The inline flag helper is used by downcall, dentry revalidation, and inode revalidation paths to mark stale attributes or dentries.

## Dependencies
The header depends on Linux kernel, memory, wait, type, and fs headers plus `coda_fs_i.h`. It sets `pr_fmt` to prefix logs with the module name.

## Integration Points
`cnode.c` assigns operation tables declared here. `dir.c` implements directory and permission functions. `file.c` implements file open/release/fsync and file operations. `cache.c` uses `ITOC()` and `coda_flag_inode()`. Other Coda files use the address-space and ioctl declarations.

## Risks
The inline conversions assume the inode belongs to Coda. `coda_flag_inode()` silently returns for NULL inode but otherwise requires valid private state. Operation table declarations must match definitions across Coda objects or linkage fails. Resetting `pr_fmt` can affect logging style for files including this header.

## Test/Build Signals
Build tests should catch operation table prototype drift and missing definitions. Runtime tests should validate inode-private conversion, flag setting under lock, operation table assignment, and helper use across regular files, directories, symlinks, and the control inode.
