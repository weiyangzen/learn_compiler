# Research: sources/linux/fs/ext2/xattr_trusted.c

## Purpose
This file implements ext2 support for `trusted.*` extended attributes.

## Important APIs and Data Structures
It defines `ext2_xattr_trusted_handler` with `XATTR_TRUSTED_PREFIX`. Handler methods delegate get/set to the ext2 xattr core using `EXT2_XATTR_INDEX_TRUSTED`; the list predicate allows listing only for callers with `CAP_SYS_ADMIN`.

## Control Flow
VFS xattr get/set calls enter the handler and immediately dispatch to shared ext2 xattr storage. List operations first check capability through `ext2_xattr_trusted_list()`.

## Dependencies
The file depends on `ext2.h`, `xattr.h`, xattr handler APIs, and the kernel capability check for `CAP_SYS_ADMIN`.

## Integration Points
`xattr.c` registers this handler in both the global ext2 handler list and namespace-index map. All actual block format, locking, allocation, and caching are handled in `xattr.c`.

## Risks
The key behavior is access control: allowing unprivileged listing of trusted names would leak privileged metadata. Set/get authorization beyond listing is expected to be enforced by the VFS xattr layer and handler prefix semantics.

## Test and Build Signals
Build with ext2 xattr support. Runtime tests should verify privileged and unprivileged listing of `trusted.*`, successful privileged get/set/delete, and expected errors when xattr support or storage is unavailable.
