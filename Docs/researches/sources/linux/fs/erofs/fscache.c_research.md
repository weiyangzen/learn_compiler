# Research: sources/linux/fs/erofs/fscache.c

## Purpose
This file implements deprecated EROFS fscache-backed on-demand read support, including cache IO request handling, pseudo inodes for blobs, shared-domain volume/cookie management, and address-space operations for fscache data access.

## Important APIs/Data Structures
Public APIs include `erofs_fscache_register_fs`, `erofs_fscache_unregister_fs`, `erofs_fscache_register_cookie`, `erofs_fscache_unregister_cookie`, `erofs_fscache_bio_alloc`, `erofs_fscache_submit_bio`, and `erofs_fscache_access_aops`. Important structures are `struct erofs_fscache_io`, `struct erofs_fscache_rq`, `struct erofs_fscache_bio`, `struct erofs_domain`, and `struct erofs_fscache`.

## Control Flow
Cache reads begin by acquiring netfs cache resources for a cookie and repeatedly preparing on-demand reads, issuing `fscache_read`, and advancing the iterator. Folio read/readahead allocates request state, maps file ranges with `erofs_map_blocks`, copies inline metadata, zero-fills holes, or reads mapped data from the appropriate fscache cookie. Completion walks the mapping xarray and unlocks folios, marking them uptodate if no error occurred. Registration creates or reuses fscache volumes and cookies, optionally under shared domains with a global pseudo mount and shared cookie list; unregister drops cookies, volumes, domains, inodes, and references.

## Dependencies
The file depends on `linux/fscache.h`, netfs cache resources, EROFS mapping helpers, anonymous inodes, global mutex-protected lists, xarray folio lookup, and fscache volume/cookie APIs.

## Integration Points
`erofs_get_aops` selects `erofs_fscache_access_aops` for on-demand non-fileio mounts without a block device. Superblock mount/kill code outside this subset calls register/unregister. Compression and other IO layers can allocate fscache bios for mapped devices.

## Risks
The feature is marked deprecated. Async reference counting across request, IO, and bio objects is subtle; missing puts can leak, while premature completion can unlock folios early. Shared domains must enforce primary blob uniqueness and release the pseudo mount only when the last domain disappears.

## Test/Build Signals
Tests should cover fscache mount registration, shared-domain reuse and duplicate rejection, metadata folio reads, data readahead, inline and hole reads, bio submission, async error propagation to folios, and unregister cleanup.
