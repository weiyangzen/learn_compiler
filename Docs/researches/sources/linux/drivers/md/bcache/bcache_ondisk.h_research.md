# Research: sources/linux/drivers/md/bcache/bcache_ondisk.h

## Purpose
This header defines bcache on-disk formats and bitfield accessors for keys, pointers, superblocks, journal entries, bucket priority sets, UUID entries, and btree node sets.

## Important APIs/Data Structures
`struct bkey` is the core key-plus-pointer format, with generated accessors for inode, offset, size, dirty flag, checksum bits, pointer count, pointer device, pointer offset, and pointer generation. `struct cache_sb_disk` is the persisted superblock; `struct cache_sb` is the in-memory representation. Other persisted formats include `struct jset`, `struct prio_set`, `struct uuid_entry`, and `struct bset`.

## Control Flow
The file provides inline operations rather than runtime control flow. Callers construct keys with `KEY()`, derive `START_KEY()`, iterate via `bkey_next()`/`bkey_idx()`, copy padded keys, check backing-device superblocks with `SB_IS_BDEV()`, and compute metadata magic values from the cache-set UUID.

## Dependencies
It uses Linux fixed-width types and syscall-note licensing because the formats are externally visible. It is included by bcache internal headers and source files that read/write metadata.

## Integration Points
Allocator, bset, btree, journal, superblock, and GC code all depend on these layouts. Userspace tooling and disk compatibility depend on these definitions remaining stable. The on-disk and in-memory superblock structures are explicitly not identical.

## Risks
Any field layout change is an on-disk format change. Bitfield accessor offsets must stay consistent with persisted data. The note that `KEY_OFFSET()` is effectively 64-bit only until the next format change highlights compatibility constraints.

## Test/Build Signals
Build validates accessor use. Runtime signals include successful superblock parsing, checksum validation, journal replay, btree node reads, and correct stale-pointer detection from pointer generation fields.
