# Research: sources/linux/fs/orangefs/orangefs-kernel.h

## Purpose
This is the central private OrangeFS kernel header. It defines core constants, operation state, private inode and superblock structures, stats and cache structures, helper macros, and cross-file function/global declarations for the OrangeFS VFS client.

## Important APIs and Data Structures
Key structures include `struct orangefs_kernel_op_s`, `struct orangefs_inode_s`, `struct orangefs_sb_info_s`, `struct orangefs_stats`, `struct orangefs_cached_xattr`, and `struct orangefs_write_range`. Important helpers and macros include operation state setters/testers, `put_cancel()`, `set_op_state_purged()`, `ORANGEFS_I()`, `ORANGEFS_SB()`, `orangefs_khandle_to_ino()`, `get_khandle_from_ino()`, `is_root_handle()`, `match_handle()`, `get_interruptible_flag()`, `fill_default_sys_attrs()`, and `orangefs_set_timeout()`. It declares OrangeFS VFS operations, cache lifecycle, device lifecycle, inode operations, file I/O helpers, service operation APIs, globals, and operation flags.

## Control Flow
The header has inline control flow for state transitions and helpers. Operation completion sets `OP_VFS_STATE_SERVICED` and completes the waitqueue. Purging either releases cancel operations through `put_cancel()` or marks normal operations purged and wakes waiters. Handle helpers compare root/current handles and generate inode numbers. `fill_default_sys_attrs()` initializes server attributes from current credentials and mode. `orangefs_set_timeout()` records a future dentry expiry in `d_fsdata`.

## Dependencies
It includes broad Linux VFS, fs_context, mount, page-cache, wait, poll, rwsem, xattr, exportfs, hashtable, and usercopy headers, plus `orangefs-dev-proto.h`. It also depends on protocol types such as object references, handles, attributes, and mode translation helpers.

## Integration Points
Almost every OrangeFS implementation file includes this header. It is the contract connecting module initialization, request queues, device I/O, file operations, inode operations, directory operations, dcache revalidation, ACL/xattr handling, sysfs/debugfs, and utility routines.

## Risks
Because this header owns shared state and inline state transitions, mistakes affect the whole filesystem. Operation state flags are bit values but some setters assign exact states while purge ORs a bit, so callers must use the provided predicates. `d_fsdata` stores timeout values as a pointer-sized cast, which is conventional here but type-unsafe. Many extern globals make initialization and teardown ordering important.

## Test and Build Signals
Build validation is all OrangeFS objects compiling against this header. Runtime signals include correct operation state transitions under normal completion, cancellation, daemon purge, and retry; correct private inode/superblock access; correct dentry timeout behavior; and stable service-operation behavior across all VFS paths.
