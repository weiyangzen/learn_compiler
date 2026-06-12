# Research: sources/linux/fs/ocfs2/acl.h

## Purpose
`acl.h` declares the OCFS2 ACL storage entry format and exports ACL operations used by inode, chmod, and inode-creation paths.

## Important APIs/Data Structures
- `struct ocfs2_acl_entry` stores an ACL entry on disk or in xattr payload form with little-endian tag, permission, and id fields.
- `ocfs2_iop_get_acl()` is the inode-operation ACL lookup entry point.
- `ocfs2_iop_set_acl()` is the inode-operation ACL set entry point.
- `ocfs2_acl_chmod()` updates ACLs after mode changes.
- `ocfs2_init_acl()` initializes ACLs for newly created inodes, using optional journal and allocation contexts.

## Control Flow
The header has no runtime control flow. It defines the data format consumed by `acl.c` conversion helpers and exposes the functions that other OCFS2 files call when ACLs are read, written, changed by chmod, or initialized during inode creation.

## Dependencies
The header includes `linux/posix_acl_xattr.h` and relies on declarations for kernel inode, dentry, mnt idmap, buffer head, journal handle, and OCFS2 allocation context types being visible through including translation units.

## Integration Points
- `acl.c` implements all function declarations and uses `struct ocfs2_acl_entry`.
- OCFS2 inode operations use `ocfs2_iop_get_acl()` and `ocfs2_iop_set_acl()`.
- File mode and inode creation paths use `ocfs2_acl_chmod()` and `ocfs2_init_acl()`.
- The Makefile includes `acl.o` in the core OCFS2 object, making this header part of the core filesystem interface.

## Risks
- Changes to `struct ocfs2_acl_entry` would alter the on-disk/xattr ACL representation and must remain backward compatible.
- The function prototypes expose journal and allocation contexts, so callers must pass contexts that match the transaction and xattr update requirements.
- The header relies on external type visibility rather than including every defining header, which is normal for kernel code but can create compile-order sensitivity if includes are changed.

## Test/Build Signals
- Compile checks should verify every translation unit including this header has the needed type declarations.
- ACL xattr round-trip tests should validate `ocfs2_acl_entry` endian conversion through `acl.c`.
- Inode operation, chmod, and creation tests should cover each exported function.
