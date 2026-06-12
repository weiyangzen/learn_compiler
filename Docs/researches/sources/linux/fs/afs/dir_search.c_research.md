# Research: sources/linux/fs/afs/dir_search.c

## Purpose
`dir_search.c` implements name hashing and hash-bucket lookup inside the locally cached AFS directory blob. It is the focused lookup helper used by `dir.c` for normal dentry lookup and by `dir_edit.c` when removing entries from the cached directory.

## Important APIs and data structures
- `afs_dir_hash_name()` computes the AFS directory bucket from a `struct qstr`.
- `afs_dir_init_iter()` initializes `struct afs_dir_iter` with required slot count, bucket, loop guard, and previous-entry state.
- `afs_dir_find_block()` locates and maps a specific 2048-byte directory block inside `dvnode->directory`.
- `afs_dir_search_bucket()` walks one hash chain and returns the entry slot or `-ENOENT`/`-ESTALE`.
- `afs_dir_search()` wraps cache loading, retry, version capture, and bucket search.

## Control flow
The top-level search initializes an iterator, calls `afs_read_dir()` to obtain a validated cached directory under `validate_lock`, records the inode version, and searches the selected bucket. Bucket search maps block 0, reads the bucket head from the metadata hashtable, follows `hash_next` links, validates reserved-slot boundaries, compares the NUL-terminated name, and returns the found FID. A loop counter derived from directory size prevents infinite hash-chain traversal.

## Dependencies
This file depends on `internal.h`, `afs_fs.h`, and `xdr_fs.h` for AFS directory constants, vnode flags, and XDR directory structures. It uses `i_size_read()`, folio queues, `kmap_local_folio()`, endian conversions, `afs_read_dir()`, and `afs_invalidate_dir()`.

## Integration points
`afs_do_lookup()` in `dir.c` calls `afs_dir_search()` for fast hashed lookup before optional inline-bulk lookup-ahead. `afs_edit_dir_remove()` calls `afs_dir_search_bucket()` so it can remove an entry and repair the hash chain using `iter->prev_entry`.

## Risks
Stale or malformed cached directory data is handled by returning `-ESTALE` and invalidating the directory. The block mapper assumes `dvnode->directory_size` and folio positions match block offsets; mismatches invalidate the cache. The chain walker must guard reserved slots, block bounds, and loops to avoid trusting corrupt server data or a locally corrupted cache.

## Test/build signals
Build signals are references from `dir.c` and `dir_edit.c` resolving against these helper symbols. Runtime signals include successful lookup by name after `afs_read_dir()`, retry on `-ESTALE`, correct `_dir_version` capture for dentry validation, and invalidation traces for stale iterators, bad block mapping, or hash-chain loops.
