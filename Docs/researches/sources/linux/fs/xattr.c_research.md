# Research: sources/linux/fs/xattr.c

## Purpose
`fs/xattr.c` is the VFS extended attribute core. It routes `setxattr`, `getxattr`, `listxattr`, and `removexattr` syscalls through path or file lookup, permission checks, LSM hooks, POSIX ACL special handling, filesystem `xattr_handler` callbacks, and notification/audit/write-mount plumbing. It also provides generic helpers for filesystems that expose a handler array and an in-memory `simple_xattrs` implementation backed by `rhashtable`.

## Important APIs/data structures
- `xattr_resolve_name` maps a full name such as `user.foo` to a filesystem `struct xattr_handler` and passes only the suffix to the handler.
- `may_write_xattr` and `xattr_permission` enforce immutable/append-only/unmapped-id checks plus namespace-specific rules for `security.*`, `system.*`, `trusted.*`, and `user.*`.
- VFS APIs include `vfs_setxattr`, `vfs_getxattr`, `vfs_getxattr_alloc`, `vfs_listxattr`, `vfs_removexattr`, and the lower-level `__vfs_*` variants.
- Syscall helpers use `struct xattr_name`, `struct kernel_xattr_ctx`, and `struct xattr_args` for imported names, user buffers, and modern `*xattrat` argument passing.
- Generic/simple helpers include `generic_listxattr`, `xattr_full_name`, `simple_xattr_get`, `simple_xattr_set`, `simple_xattr_set_limited`, `simple_xattr_list`, `simple_xattrs_lazy_alloc`, and `simple_xattrs_free`.

## Control flow
Set operations import the name and optional value with `setxattr_copy`, resolve either a file descriptor or pathname in `path_setxattrat`, acquire write access with `mnt_want_write*`, special-case POSIX ACL names via `do_set_acl`, and otherwise call `vfs_setxattr`. `vfs_setxattr` converts capability xattrs when needed, locks the inode, checks permissions and LSM policy, breaks delegations, calls the filesystem handler, and retries after delegation break.

Get operations import the name, optionally allocate a kernel buffer capped by `XATTR_SIZE_MAX`, special-case ACLs, then call `vfs_getxattr`. The VFS path checks namespace permissions and LSM get hooks, gives active security modules first chance at `security.*`, and otherwise dispatches to the xattr handler. List operations call `vfs_listxattr`, which uses an inode `listxattr` operation if present or falls back to security xattrs. Remove operations mirror set: write access, ACL special-case, VFS permission/LSM/delegation, then handler `set(..., NULL, 0, XATTR_REPLACE)`.

## Dependencies
This file depends on VFS inode/dentry/path/file APIs, mount write accounting, user copy helpers, LSM hooks from `linux/security.h`, POSIX ACL helpers, fsnotify, audit, delegation handling, slab/vmalloc allocation, and `rhashtable`. Filesystems integrate by setting `inode->i_opflags & IOP_XATTR` and publishing `sb->s_xattr` handler arrays.

## Integration points
The exported `vfs_*` and `__vfs_*` functions are shared by filesystems and other kernel code needing xattr operations. The syscall wrappers provide ABI entry points including `setxattrat`, `getxattrat`, `listxattrat`, and `removexattrat`. `generic_listxattr` is a reusable filesystem helper for handler arrays. `simple_xattrs` supports pseudo filesystems and other in-memory xattr users that need VFS-like semantics without on-disk storage.

## Risks
The main risks are permission or namespace bypasses, mismatches between ACL and xattr paths, incorrect delegation retry behavior, copying beyond user-provided buffers, and inconsistent LSM handling for `security.*`. The simple-xattr path relies on external write serialization for lookup/replace/remove sequences and RCU-delayed freeing for concurrent readers. The lazy allocator publishes only one pointer; callers must avoid racing duplicate allocation policies around that store-release pattern.

## Test/build signals
Compile coverage requires the generic VFS, syscall, security, ACL, and rhashtable headers to remain consistent with the exported symbols here. Runtime signals include xfstests or LTP xattr syscall coverage across path, link, file-descriptor, `AT_EMPTY_PATH`, ACL, LSM, trusted namespace, immutable inode, append-only inode, unmapped id, and large-buffer cases. Simple-xattr users should exercise create, replace, remove, list filtering, limit enforcement, lazy allocation, and RCU-safe freeing.
