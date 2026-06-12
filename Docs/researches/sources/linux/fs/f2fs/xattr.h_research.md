# Research: sources/linux/fs/f2fs/xattr.h

## Purpose

`xattr.h` defines the F2FS on-disk extended-attribute format, namespace indexes, sizing/alignment helpers, iteration macros, exported xattr APIs, and configuration-dependent stubs. It is the contract shared by F2FS xattr implementation, verity, encryption, ACL/security setup, and superblock registration.

## Important APIs and Data Structures

- `F2FS_XATTR_MAGIC` identifies initialized xattr storage, and `F2FS_XATTR_REFCOUNT_MAX` documents the maximum attribute-block reference count.
- Namespace indexes include user, POSIX ACL access/default, trusted, Lustre, security, advise, encryption, and verity indexes.
- `F2FS_SYSTEM_ADVISE_NAME`, `F2FS_XATTR_NAME_ENCRYPTION_CONTEXT`, and `F2FS_XATTR_NAME_VERITY` define special attribute names.
- `struct f2fs_xattr_header` contains magic, refcount, and reserved fields.
- `struct f2fs_xattr_entry` contains namespace index, name length, value size, and a flexible name/value payload.
- Macros such as `XATTR_HDR()`, `XATTR_ENTRY()`, `XATTR_FIRST_ENTRY()`, `XATTR_ALIGN()`, `ENTRY_SIZE()`, `XATTR_NEXT_ENTRY()`, `IS_XATTR_LAST_ENTRY()`, and `list_for_each_xattr()` define the packed layout traversal API.
- Size macros including `VALID_XATTR_BLOCK_SIZE`, `XATTR_SIZE()`, `MIN_OFFSET()`, `MAX_VALUE_LEN()`, `MIN_INLINE_XATTR_SIZE`, `MAX_INLINE_XATTR_SIZE`, and `DEFAULT_XATTR_SLAB_SIZE` define storage limits.
- Exported functions include `f2fs_setxattr()`, `f2fs_getxattr()`, `f2fs_listxattr()`, `f2fs_init_xattr_cache()`, `f2fs_destroy_xattr_cache()`, and `f2fs_init_security()`.

## Control Flow

The header itself has no runtime flow, but it dictates how `xattr.c` walks xattr storage. An xattr area starts with `struct f2fs_xattr_header`, followed by aligned `struct f2fs_xattr_entry` records, and terminates when the next 32-bit word is zero. Inline xattr space may be combined with one external xattr node block; `XATTR_SIZE()` and `MIN_OFFSET()` compute the searchable area and value limits for a specific inode.

When xattr support is disabled, the header makes `f2fs_xattr_handlers` and `f2fs_listxattr` null and provides `-EOPNOTSUPP` inline stubs for get/set. When security support is disabled, `f2fs_init_security()` becomes a no-op.

## Dependencies

This file depends on Linux init and xattr headers plus F2FS inode/layout helpers referenced by the sizing macros, including `F2FS_I()`, `inline_xattr_size()`, inode address constants, and node footer sizing. It is included by F2FS xattr and verity code and indirectly by superblock setup.

## Integration Points

- `xattr.c` implements the prototypes and uses all layout macros to parse and persist attributes.
- `verity.c` uses the verity index/name to store descriptor locations.
- Encryption code uses the encryption context index/name and relies on the index matching ext4's encryption index.
- `super.c` uses `f2fs_xattr_handlers` for `sb->s_xattr` and initializes/destroys the xattr cache during module lifecycle.
- ACL and security paths depend on the namespace constants and `f2fs_init_security()` declaration.

## Risks

The macros operate on raw pointers and packed on-disk data, so incorrect bounds checking by callers can walk beyond inline or node storage. Value-size and entry-size computations must stay aligned with the actual on-disk format. Configuration stubs mean callers must handle `-EOPNOTSUPP` cleanly when xattrs are disabled. Changing namespace index values would break on-disk compatibility, especially encryption and verity indexes.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_F2FS_FS_XATTR` on and off, plus security and POSIX ACL combinations. Runtime signals are indirect: xattr get/set/list behavior, correct inline xattr sizing, correct maximum value rejection, fs-verity and fscrypt metadata storage, and no xattr symbol references when support is disabled.
