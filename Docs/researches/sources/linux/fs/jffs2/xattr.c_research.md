# Research: sources/linux/fs/jffs2/xattr.c

## Purpose
This file implements the JFFS2 extended attribute subsystem: persistent xattr data nodes, inode-to-xattr reference nodes, VFS-facing list/get/set helpers, mount-time reconstruction, garbage-collection relocation, and final release hooks. It converts raw flash xattr/xref nodes into in-memory `jffs2_xattr_datum` and `jffs2_xattr_ref` objects, deduplicates identical name/value pairs, and keeps flash-space accounting consistent while nodes move or become obsolete.

## Important APIs/Data Structures
Key exported APIs are `jffs2_init_xattr_subsystem`, `jffs2_build_xattr_subsystem`, `jffs2_clear_xattr_subsystem`, `jffs2_setup_xattr_datum`, `jffs2_listxattr`, `do_jffs2_getxattr`, `do_jffs2_setxattr`, `jffs2_garbage_collect_xattr_datum`, `jffs2_garbage_collect_xattr_ref`, `jffs2_verify_xattr`, `jffs2_release_xattr_datum`, and `jffs2_release_xattr_ref`. The file relies on `struct jffs2_xattr_datum` for a cached xattr name/value and raw-node chain, and `struct jffs2_xattr_ref` for the inode-to-xattr binding. The handler table `jffs2_xattr_handlers` exposes user, security, and trusted namespaces according to configuration.

## Control Flow
Mount starts with `jffs2_init_xattr_subsystem`, then scanning calls `jffs2_setup_xattr_datum` for discovered xattr nodes while xrefs accumulate in `c->xref_temp`. `jffs2_build_xattr_subsystem` merges duplicate xrefs, verifies unchecked xrefs, binds live xrefs to inode caches and xdata, and moves unchecked or orphan xdata to the appropriate lists. Runtime lookup first calls `check_xattr_ref_inode` to remove duplicate per-inode names, then list/get paths use a read lock and upgrade to a write lock when an unloaded datum must be loaded. Set reserves xattr-node space, creates or reuses a datum, completes that reservation, reserves xref space, then replaces or creates the xref.

## Dependencies
The file depends on JFFS2 raw node helpers, flash I/O (`jffs2_flash_read`, `jffs2_flash_write`, `jffs2_flash_writev`), reservation helpers, raw-node references, CRC32 validation, inode caches, eraseblock accounting, xattr namespace definitions, and POSIX ACL no-op handlers for listing ACL-prefixed xattrs. Synchronization uses `c->xattr_sem` and `c->erase_completion_lock`.

## Integration Points
The VFS namespace wrappers in sibling xattr files call `do_jffs2_getxattr` and `do_jffs2_setxattr`. Mount/build code integrates through setup/build/clear functions. Inode eviction and inode-cache teardown integrate through `jffs2_xattr_delete_inode` and `jffs2_xattr_free_inode`. Garbage collection invokes the xattr datum/ref relocation functions and later release hooks when raw nodes reach terminal state.

## Risks
The main risks are lock transitions between read and write `xattr_sem`, object lifetime under `erase_completion_lock`, and consistency between raw-node flags and flash accounting. Corrupt nodes return a positive `JFFS2_XATTR_IS_CORRUPTED`, while transient I/O errors return negative values; callers must preserve that distinction. `do_jffs2_setxattr` has two flash reservations and temporarily drops the xattr lock between datum creation and xref reservation, so error rollback and stale `ref` handling are delicate. Cache reclamation can unload datum payloads unless `JFFS2_XFLAGS_BIND` protects them.

## Test/Build Signals
Build coverage requires `CONFIG_JFFS2_FS_XATTR`; security and POSIX ACL cases add conditional handler/listing paths. Useful tests include mount-time rebuild with duplicate xrefs, CRC-corrupt xattr nodes, list/get of unloaded cached data, set with `XATTR_CREATE` and `XATTR_REPLACE`, delete via null buffer, GC relocation of live/dead xrefs, and unmount cleanup without leaked xattr objects.
