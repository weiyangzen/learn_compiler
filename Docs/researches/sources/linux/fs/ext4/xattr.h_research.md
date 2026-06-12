# Research: sources/linux/fs/ext4/xattr.h

## Purpose

This header defines ext4's extended attribute on-disk structures, layout macros, namespace indexes, internal request/search structures, locking helpers, and function prototypes shared by ext4 xattr implementation files and other ext4 subsystems.

## Important APIs/Data Structures

- On-disk structs: `struct ext4_xattr_header`, `struct ext4_xattr_ibody_header`, and `struct ext4_xattr_entry`.
- Namespace constants include user, POSIX ACL access/default, trusted, Lustre, security, system, richacl, encryption, and Hurd indexes.
- Layout macros include `EXT4_XATTR_LEN`, `EXT4_XATTR_NEXT`, `EXT4_XATTR_SIZE`, `IHDR`, `ITAIL`, `IFIRST`, `BHDR`, `BFIRST`, and `IS_LAST_ENTRY`.
- Operational structs: `struct ext4_xattr_info`, `struct ext4_xattr_search`, `struct ext4_xattr_ibody_find`, and `struct ext4_xattr_inode_array`.
- Lock helpers `ext4_write_lock_xattr`, `ext4_write_trylock_xattr`, and `ext4_write_unlock_xattr` wrap `EXT4_I(inode)->xattr_sem` and temporarily set `EXT4_STATE_NO_EXPAND`.
- Exported APIs include xattr get/set/list, journal-credit calculation, inode deletion cleanup, inode extra-size expansion, EA inode eviction, ibody helpers, cache lifecycle, security initialization, and inode-usage accounting.

## Control Flow

The header does not implement full algorithms, but it encodes the layout rules used by `xattr.c`. In-inode xattrs begin after the dynamic inode extra area via `IHDR`/`IFIRST`, while block xattrs begin after a full xattr block header via `BHDR`/`BFIRST`. Entry iteration advances with `EXT4_XATTR_NEXT` until a zero dword terminator is found.

The write-lock helpers are part of mutation control flow: callers take `xattr_sem`, save whether `EXT4_STATE_NO_EXPAND` was already set, set it to avoid recursive inode expansion while xattrs are being modified, and restore it on unlock.

## Dependencies

The header depends on Linux xattr APIs and ext4 internal headers for inode sizes and state bits. It conditionally exposes security and lockdep helpers depending on `CONFIG_EXT4_FS_SECURITY` and `CONFIG_LOCKDEP`.

## Integration Points

- Included by all ext4 namespace handler files and the core xattr implementation.
- Exposes `ext4_xattr_handlers` for VFS inode operations.
- Exposes `EXT4_XATTR_NAME_ENCRYPTION_CONTEXT`, allowing the encryption context to be represented as an ext4 xattr entry.
- Bridges xattr cleanup with inode eviction through `ext4_xattr_delete_inode` and `ext4_xattr_inode_array_free`.

## Risks

- Layout macros perform pointer arithmetic over raw on-disk data; wrong bounds checking in callers can lead to corrupt parsing.
- `EXT4_STATE_NO_EXPAND` is intentionally overloaded, so callers must use the lock helpers to preserve the previous state.
- Namespace index values are on-disk ABI and cannot be casually changed.
- `EXT4_XATTR_SIZE_MAX` is larger than current UAPI `XATTR_SIZE_MAX` for consistency checking, which can be surprising when comparing validation layers.

## Test/Build Signals

- Compile coverage should include combinations with and without POSIX ACLs, security labels, and lockdep.
- Runtime validation comes from all ext4 xattr operations because every parser, iterator, and setter depends on these layout macros.
