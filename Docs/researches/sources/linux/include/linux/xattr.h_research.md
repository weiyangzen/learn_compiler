# Research: sources/linux/include/linux/xattr.h

## Purpose
This header declares VFS extended-attribute interfaces, xattr handler dispatch structures for filesystems, and a small in-memory `simple_xattrs` implementation used by pseudo filesystems. It bridges UAPI xattr names and flags with kernel inode, dentry, idmap, permission, and storage helpers.

## Important APIs/Data Structures
`is_posix_acl_xattr()` recognizes the POSIX ACL access and default xattr names. `struct xattr_handler` describes exact-name or prefix-based handlers with optional list filtering plus `get` and `set` callbacks. `xattr_handler_can_list()`, `xattr_full_name()`, and `xattr_prefix()` support handler matching and presentation. VFS entry points include `__vfs_getxattr()`, `vfs_getxattr()`, `vfs_listxattr()`, `__vfs_setxattr()`, `__vfs_setxattr_noperm()`, `__vfs_setxattr_locked()`, `vfs_setxattr()`, `__vfs_removexattr()`, `__vfs_removexattr_locked()`, and `vfs_removexattr()`. `struct xattr` carries name/value pairs for bulk work.

The simple storage path uses `struct simple_xattrs` with an `rhashtable`, `struct simple_xattr` with hash node, RCU head, name, size, and flexible value array, and `struct simple_xattr_limits` with atomic count and byte totals. Helpers include allocation, free, get, set, limited set, list, add, and space-accounting functions. `DEFINE_CLASS(simple_xattr, ...)` and `DEFINE_CLASS(simple_xattrs, ...)` provide cleanup-class wrappers.

## Control Flow
Filesystem code supplies xattr handlers, and VFS xattr calls resolve the requested name to a handler before invoking the handler's list, get, or set operation with the relevant idmap, dentry, inode, value buffer, size, and flags. Locked and noperm variants split permission and delegation handling from the lower-level operation. Simple xattrs initialize an rhashtable, allocate entries with copied values, insert or replace by name, list visible names into a caller buffer, and free entries through direct or RCU-aware teardown. Limited sets update atomic counters to enforce maximum count and value bytes for user attributes.

## Dependencies
The header includes slab allocation, core types, spinlock, MM, rhashtable type declarations, user namespace support, and `uapi/linux/xattr.h`. It depends on VFS types such as `struct inode`, `struct dentry`, `struct mnt_idmap`, and `struct delegated_inode`; POSIX ACL xattr constants; rhashtable and RCU lifetime rules; atomic counters; and kernel cleanup-class macros.

## Integration Points
Filesystems include this header to implement their xattr operation tables and to call VFS helpers from inode or dentry paths. Security modules, POSIX ACL code, user namespace idmapping, and network/export logic can all sit around these VFS calls. Pseudo filesystems can use `simple_xattrs` instead of implementing a custom name/value store, while still exposing attributes through the standard VFS list/get/set/remove interfaces.

## Risks
Handler matching distinguishes exact `name` from `prefix` plus non-empty suffix; incorrect handler definitions can expose or hide attributes. Set paths must honor idmap and permission semantics or risk ownership and privilege bugs. Buffer sizing for list and get calls must handle probe calls and `-ERANGE` style behavior. Simple xattr limits only cover the limited helper and must be kept consistent on replace and remove. Flexible array allocation must include name/value space correctly, and RCU freeing is required when readers may still hold references.

## Test/Build Signals
Build signals include filesystems with custom xattr handlers, POSIX ACL support, user namespace/idmapped mount configurations, and rhashtable users. Runtime signals include list/get/set/remove behavior for exact names and prefixes, permission failures, delegation retry paths, ACL name recognition, simple xattr limit enforcement at `SIMPLE_XATTR_MAX_NR` and `SIMPLE_XATTR_MAX_SIZE`, RCU-safe replacement/freeing, and cleanup-class destruction paths.
