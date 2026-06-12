# Research: sources/linux/fs/jfs/jfs_xattr.h

## Purpose

`jfs_xattr.h` defines the on-disk JFS extended-attribute list format and declares xattr/security integration APIs. It provides size and traversal macros for variable-length EA records stored either inline or in extents referenced by JFS metadata.

## Important APIs/Data Structures

- `struct jfs_ea` stores one extended attribute: flag byte, name length, little-endian value length, and a flexible `name[]` field that includes a NUL terminator; the value immediately follows the name.
- `struct jfs_ea_list` stores the little-endian total byte size and a variable-length array of `struct jfs_ea`.
- Size constants: `MAXEASIZE` and `MAXEALISTSIZE`, both 65535.
- Traversal macros: `EA_SIZE()`, `NEXT_EA()`, `FIRST_EA()`, `EALIST_SIZE()`, and `END_EALIST()`.
- Public APIs: `__jfs_setxattr()`, `__jfs_getxattr()`, `jfs_listxattr()`, `jfs_xattr_handlers`, and conditional `jfs_init_security()`.

## Control Flow

The header has no implementation flow, but callers traverse an EA list by starting at `FIRST_EA(ealist)`, comparing each pointer against `END_EALIST(ealist)`, and advancing with `NEXT_EA(ea)`. `EA_SIZE()` accounts for the fixed header, name bytes plus terminator, and converted little-endian value length. Security initialization is either provided by the JFS security implementation when `CONFIG_JFS_SECURITY` is enabled or compiled as a no-op inline returning zero.

## Dependencies

The header includes Linux xattr declarations and relies on JFS transaction and inode types being visible through includers for `tid_t` and `struct inode`. It uses Linux endian helpers for value/list sizes.

## Integration Points

- Xattr implementation code outside this subset implements the declared set/get/list handlers and uses the record traversal macros.
- `jfs_txnmgr.c` updates EA/ACL extent allocations through `txEA()` using `dxd_t` descriptors when xattr storage changes.
- VFS xattr dispatch uses `jfs_xattr_handlers`.
- Security label initialization hooks into inode creation through `jfs_init_security()`.

## Risks

- EA records are variable length and only bounded by list size; callers must validate that `NEXT_EA()` does not step past `END_EALIST()`.
- `EA_SIZE()` includes a compatibility NUL terminator after the name; omitting it would misplace values and break OS/2-compatible layout.
- Maximum sizes are 16-bit; value-length and total-size conversions must remain little-endian aware.
- The no-op security initializer under disabled security can hide missing labels in configurations that expect them.

## Test/Build Signals

- Xattr tests should cover empty lists, multiple attributes, maximum-size attributes, malformed sizes, and list traversal boundaries.
- Builds should cover both `CONFIG_JFS_SECURITY=y` and disabled configurations.
- VFS integration tests should exercise set/get/list/remove plus security xattr initialization on create.
