# Research: sources/linux/fs/xfs/scrub/xfblob.c

## Purpose
This file implements variable-sized blob storage on top of an xfile for scrub and repair code. It appends blobs to a shmem-backed file and returns a file-offset cookie for later retrieval or discard.

## Important APIs/data structures
The on-disk/in-xfile record header is `struct xb_key`, containing `XB_KEY_MAGIC`, blob size, and self-offset, followed immediately by blob bytes. Public APIs are `xfblob_create`, `xfblob_destroy`, `xfblob_load`, `xfblob_store`, `xfblob_free`, `xfblob_bytes`, and `xfblob_truncate`. `struct xfblob` stores the backing `xfile` and the next append offset.

## Control flow
Creation opens an xfile and initializes `last_offset` to `PAGE_SIZE`, leaving the first page unused. Store writes the key at `last_offset`, writes blob data after it, returns the old offset as the cookie, and advances `last_offset`; on data-write failure it discards the key. Load reads and validates the key magic and offset, checks caller buffer capacity, and reads the stored blob bytes. Free validates the key and discards the key plus blob range. Truncate discards everything from `PAGE_SIZE` onward and resets append position.

## Dependencies
The implementation depends on xfile create/load/store/discard/bytes APIs, XFS scrub allocation flags, packed structure layout, `PAGE_SIZE`, and `MAX_LFS_FILESIZE`.

## Integration points
`xfblob.h` exposes convenience wrappers for `struct xfs_name`. Other scrub repair code can use blob cookies in fixed-size records, for example alongside xfarray indexes, to avoid embedding variable-length names or values directly.

## Risks
Cookies are raw offsets, so stale or corrupted cookies are detected only by key magic and self-offset checks. `xfblob_free` discards storage but does not reuse freed space; long-running users must account for xfile growth or call truncate. Caller-provided load size must be at least the stored blob size or `-EFBIG` is returned.

## Test/build signals
Tests should cover create/destroy, multiple stores and loads, undersized load buffers, invalid cookie detection, free/discard behavior, truncate resetting `last_offset`, and `xfblob_bytes` reflecting backing xfile consumption.
