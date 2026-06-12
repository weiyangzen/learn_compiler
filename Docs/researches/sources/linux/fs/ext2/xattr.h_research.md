# Research: sources/linux/fs/ext2/xattr.h

## Purpose
This header defines ext2 extended-attribute on-disk structures, alignment helpers, namespace indexes, and feature-gated function prototypes.

## Important APIs and Data Structures
`struct ext2_xattr_header` stores magic, refcount, block count, block hash, and reserved words. `struct ext2_xattr_entry` stores namespace index, name length, value offset/size, optional value block, entry hash, and inline name. Macros such as `EXT2_XATTR_LEN()`, `EXT2_XATTR_NEXT()`, and `EXT2_XATTR_SIZE()` encode four-byte alignment rules.

## Control Flow
The header has no runtime flow, but compile-time conditionals either expose real xattr APIs or inline `-EOPNOTSUPP`/no-op stubs when `CONFIG_EXT2_FS_XATTR` is disabled. Security initialization similarly becomes a no-op unless `CONFIG_EXT2_FS_SECURITY` is enabled.

## Dependencies
It depends on Linux xattr declarations and forward-declares `struct mb_cache`. Consumers also need ext2 inode/superblock definitions for the functions declared here.

## Integration Points
Ext2 superblock setup uses `ext2_xattr_handlers` and cache lifecycle prototypes. Symlink operations use `ext2_listxattr`. Inode eviction calls `ext2_xattr_delete_inode()`. Namespace-specific handler files use the shared `ext2_xattr_get()` and `ext2_xattr_set()` declarations.

## Risks
On-disk structure and alignment macros must remain ABI-compatible with ext2 tools and existing filesystems. Stub behavior changes when xattr support is disabled can alter VFS-visible errors and operation table entries.

## Test and Build Signals
Compile both xattr-enabled and xattr-disabled ext2 configurations. For enabled builds, verify structure sizes and xattr operations; for disabled builds, ensure callers accept `-EOPNOTSUPP`, `NULL` handlers, and no-op deletion/cache teardown.
