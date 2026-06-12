# Research: sources/linux/fs/f2fs/xattr.c

## Purpose

`xattr.c` implements F2FS extended attribute handlers and the storage logic for inline xattrs plus an optional external xattr node block. It supports user, trusted, security, POSIX ACL mapping, internal advise attributes, encryption context storage, and verity descriptor-location storage.

## Important APIs and Data Structures

- `inline_xattr_slab` caches the common inline xattr buffer size for fast temporary allocation.
- `f2fs_xattr_user_handler`, `f2fs_xattr_trusted_handler`, `f2fs_xattr_security_handler`, and `f2fs_xattr_advise_handler` are VFS xattr handlers.
- `f2fs_xattr_handler_map[]` maps F2FS on-disk xattr indexes to handlers used by listing.
- `f2fs_getxattr()`, `f2fs_setxattr()`, and `f2fs_listxattr()` are the main exported xattr operations.
- `read_inline_xattr()`, `read_xattr_block()`, `read_all_xattrs()`, `lookup_all_xattrs()`, and `write_all_xattrs()` move xattr data between inode inline space, xattr node blocks, and temporary linear buffers.
- `__f2fs_setxattr()` performs entry lookup, replace/create/remove semantics, free-space accounting, entry compaction, new-entry creation, persistence, and inode metadata updates.

## Control Flow

Generic VFS xattr gets and sets first validate namespace support. `user.*` attributes require the `XATTR_USER` mount option, trusted listing requires `CAP_SYS_ADMIN`, and security xattrs are delegated to the security namespace when enabled. The special `system.advise` handler reads or updates the inode's `i_advise` bits with owner/capability checks and modifiable-bit masking.

Reads take `i_xattr_sem` unless the caller already supplies an inode folio. `lookup_all_xattrs()` allocates a buffer sized for inline plus node xattrs, reads inline data, searches inline entries, reads the node block if present, resumes searching, and reports corrupted layout through F2FS error paths. `f2fs_getxattr()` then checks caller buffer size and copies the value. `f2fs_listxattr()` reads all xattrs, walks valid entries, filters by list permission, and emits prefixed names.

Writes reject checkpoint-error and checkpoint-not-ready states, initialize quotas, balance the filesystem, acquire the global operation lock and xattr semaphore, then call `__f2fs_setxattr()`. The internal setter reads all xattrs, locates the entry, enforces `XATTR_CREATE` and `XATTR_REPLACE`, checks maximum value and available space, removes any old entry by compaction, appends the new aligned entry when requested, and writes inline and external storage back. It allocates a new xattr node when the new header size exceeds inline capacity, truncates an obsolete node when all data fits inline, updates encryption inode state for encryption context xattrs, and marks directory xattr metadata for checkpoint or fsync handling.

## Dependencies

This file depends on Linux xattr, security, POSIX ACL xattr, capability, rwsem, folio, slab, and quota infrastructure. Within F2FS it depends on inode-private fields, inline xattr sizing/address helpers, node folio access, xattr node allocation/truncation/recovery, checkpoint readiness, operation locking, filesystem balancing, inode dirtying, error handling, and segment/node metadata writeback.

## Integration Points

- `super.c` assigns `sb->s_xattr = f2fs_xattr_handlers`.
- `xattr.h` defines the on-disk header, entry layout, index constants, sizing macros, and exported prototypes.
- `verity.c` stores and reads descriptor locations through `f2fs_setxattr()` and `f2fs_getxattr()`.
- fscrypt uses the encryption xattr index/name to persist encryption context and trigger `f2fs_set_encrypted_inode()`.
- LSM initialization uses `f2fs_init_security()` to populate security xattrs during inode creation.

## Risks

The xattr layout is compact and pointer-heavy, so bounds checks around `XATTR_NEXT_ENTRY()`, inline size, node size, and `MIN_OFFSET()` are critical for corruption safety. Writes can allocate or remove xattr nodes; failure handling must correctly release NIDs and folios. Locking is split between caller-supplied folio fast paths and normal semaphore-protected paths, so callers must obey the expected context. Directory xattr changes interact with checkpoint and fsync metadata consistency. Corrupted xattr entries can trigger `SBI_NEED_FSCK` and `ERROR_CORRUPTED_XATTR`.

## Test and Build Signals

Build signals require `CONFIG_F2FS_FS_XATTR`; security integration depends on `CONFIG_F2FS_FS_SECURITY`, and ACL mapping depends on `CONFIG_F2FS_FS_POSIX_ACL`. Runtime signals include successful `getfattr`/`setfattr` in supported namespaces, correct `user_xattr` mount-option enforcement, `system.advise` permission and bitmask checks, xattr listing filters, transitions between inline-only and external-node xattr storage, removal and replacement semantics, encryption context persistence, security xattr initialization, and corruption handling on malformed xattr blocks.
