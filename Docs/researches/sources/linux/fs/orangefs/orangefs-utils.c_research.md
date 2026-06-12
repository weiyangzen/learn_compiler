# Research: sources/linux/fs/orangefs/orangefs-utils.c

## Purpose

This file provides OrangeFS utility logic for translating between Linux VFS inode state and OrangeFS protocol state. It extracts filesystem IDs from pending kernel operations, converts OrangeFS attributes into Linux inode fields, pushes dirty inode attributes back to userspace, detects stale inodes, normalizes OrangeFS protocol errors into Linux errno values, and translates Linux permission bits into OrangeFS permission bits.

## Important APIs/Data Structures

- `fsid_of_op(struct orangefs_kernel_op_s *op)` maps an operation type to the `fs_id` embedded in that operation's upcall request.
- `orangefs_inode_getattr(struct inode *inode, int flags)` fetches OrangeFS attributes through `ORANGEFS_VFS_OP_GETATTR` and updates the Linux inode.
- `orangefs_inode_check_changed(struct inode *inode)` asks userspace for type and symlink-target data to detect stale cached inodes.
- `orangefs_inode_setattr(struct inode *inode)` sends dirty VFS attribute changes through `ORANGEFS_VFS_OP_SETATTR`.
- `orangefs_normalize_to_errno(__s32 error_code)` translates OrangeFS encoded status values to Linux negative errno returns.
- `ORANGEFS_util_translate_mode(int mode)` converts Linux mode bits into OrangeFS permission flags.
- Key structures are `struct orangefs_kernel_op_s`, `struct orangefs_inode_s`, `struct ORANGEFS_sys_attr_s`, and `struct orangefs_object_kref`.

## Control Flow

`orangefs_inode_getattr()` first checks the inode cache under `inode->i_lock`. If cached attributes are still valid, dirty attributes exist, or dirty pages prevent a size refresh, it either writes attributes back or returns without an upcall. Otherwise it allocates a GETATTR operation, fills the ref and attribute mask, calls `service_operation()`, and then rechecks the cache to avoid racing with another updater. On success it validates stale type and symlink data, updates size, block accounting, uid/gid, timestamps, mode, flags, and the `getattr_time` cache expiry.

`orangefs_inode_setattr()` copies locally dirty attributes from `struct inode` into `struct ORANGEFS_sys_attr_s`, clears `attr_valid`, skips the upcall if no attribute mask was produced, and sends `ORANGEFS_OP_WRITEBACK` to `service_operation()`. A failing setattr marks non-root inodes bad. Error normalization checks success, inverted positive errors, OrangeFS protocol error bits, cancellation, encoded errno values, and unknown encodings.

## Dependencies

The file depends on `protocol.h` for OrangeFS constants and protocol structs, `orangefs-kernel.h` for inode and operation helpers, and `orangefs-bufmap.h` for shared OrangeFS kernel interfaces. It uses Linux inode locking, time helpers, uid/gid conversion, inode state helpers, and VFS bad-inode handling. Its upcalls depend on `service_operation()`, `op_alloc()`, and `op_release()` from the OrangeFS operation path.

## Integration Points

The superblock code uses `orangefs_inode_setattr()` through `orangefs_write_inode()`. Symlink, file, directory, and generic inode operation tables can reach this file through OrangeFS getattr/setattr helpers. Xattr code shares the same `orangefs_inode_s` cache timeout pattern. The `fsid_of_op()` helper is useful to request-routing code because every operation type stores the fsid in a different union member.

## Risks

Attribute caching is race-sensitive: the file intentionally rechecks cache state after a GETATTR upcall to avoid overwriting newer local state. Symlink target handling depends on fixed `ORANGEFS_NAME_MAX` buffers and maps `strscpy()` truncation to `-EIO`. Error-code decoding depends on the static `PINT_errno_mapping[]` order matching OrangeFS userspace. The block count expression and `i_blkbits = ffs(blksize)` assume sane server-provided block sizes.

## Test/Build Signals

Build coverage requires OrangeFS protocol definitions and the Linux inode API used here. Runtime signals include successful mount/stat/getattr behavior, correct mode/uid/gid/timestamp reflection, symlink reads using cached `i_link`, writeback of chmod/chown/utime changes, and expected errno mapping from userspace failures. Stale-inode paths can be exercised by server-side type or symlink target changes followed by lookup/getattr.
