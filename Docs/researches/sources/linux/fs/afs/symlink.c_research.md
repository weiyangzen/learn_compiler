# Research: sources/linux/fs/afs/symlink.c

## Purpose
`symlink.c` handles AFS symlink content caching, reading, invalidation, VFS `get_link`/`readlink`, and writeback of newly created symlink content to the local cache.

## Important APIs/Data Structures
- `struct afs_symlink` is an RCU/refcounted copy of symlink text.
- `afs_invalidate_symlink()`, `afs_evict_symlink()`, and `afs_init_new_symlink()` manage symlink cache lifetime.
- `afs_get_link()` is the VFS `get_link` operation and supports RCU pathwalk.
- `afs_readlink()` copies symlink content to userspace.
- `afs_symlink_writepages()` writes cached symlink content through netfs/fscache.
- Operation tables: `afs_symlink_inode_operations` and `afs_symlink_aops`.

## Control Flow
When a symlink is missing from memory, `afs_get_link()` obtains `validate_lock` for writing, reads the whole symlink in one `netfs_read_single()` call, copies it into an `afs_symlink`, installs it by RCU, then returns a refcounted delayed-call pointer. RCU pathwalk can use an existing valid symlink but returns `-ECHILD` if validation or blocking I/O is needed. Newly created symlinks install content immediately and optionally prepare a folio queue for cache writeback. Invalidation swaps out the RCU pointer; eviction drops it unconditionally.

## Dependencies
The file depends on VFS link operations, netfs single-read/writeback helpers, fscache cookies, folio queues, inode size, validation, RCU, and AFS vnode flags/callback promises.

## Integration Points
`mntpt.c` reads special mountpoint symlinks through `afs_get_link()` and `afs_readlink()`. `validation.c` calls `afs_invalidate_symlink()` when callback or scrub state invalidates a symlink. Creation operations pass newly allocated symlink content through `op->create.symlink`.

## Risks
AFS symlinks must be read in a single unit to avoid inconsistent content if changed between reads. Symlink size is capped at `PAGE_SIZE - 1`; larger content returns `-EFBIG`. RCU pathwalk must not take blocking locks. Cache writeback depends on callback promise validity; stale or missing promises discard temporary buffers instead.

## Test/Build Signals
Runtime coverage should include normal `readlink`, RCU pathwalk fallback, symlink invalidation after callback break, oversized symlink rejection, newly created symlink cache writeback, and mountpoint symlink parsing. Build coverage depends on netfs and address-space operation signatures.
