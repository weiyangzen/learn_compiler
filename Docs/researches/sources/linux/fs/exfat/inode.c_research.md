# Research: sources/linux/fs/exfat/inode.c

## Purpose

`inode.c` connects exFAT directory-entry metadata to VFS inodes and page-cache block mapping. It writes inode metadata back to on-disk dentry sets, maps logical file blocks to physical sectors with allocation on write, implements address-space operations, maintains an inode hash by on-disk position, builds inodes from lookup results, and evicts/truncates deleted inodes.

## Important APIs/data structures

- Public APIs: `__exfat_write_inode()`, `exfat_write_inode()`, `exfat_sync_inode()`, `exfat_block_truncate_page()`, `exfat_hash_inode()`, `exfat_unhash_inode()`, `exfat_iget()`, `exfat_build_inode()`, and `exfat_evict_inode()`.
- Internal mapping helpers: `exfat_map_cluster()`, `exfat_get_block()`, read/write/direct-I/O address-space callbacks, and `exfat_fill_inode()`.
- `exfat_aops` provides `read_folio`, `readahead`, `writepages`, `write_begin`, `write_end`, `direct_IO`, `bmap`, and migration support.
- The inode hash uses `EXFAT_HASH_BITS`, `i_pos`, `inode_hash_lock`, and `i_hash_fat`.

## Control flow

Writeback through `exfat_write_inode()` locks `s_lock` and calls `__exfat_write_inode()`, which skips root/deleted special cases, reads the owning dentry set, writes attributes, timestamps, size, valid size, allocation flags, start cluster, and checksum, then flushes dirty buffers as requested. Block mapping via `exfat_get_block()` locks `s_lock`, calculates cluster offsets, calls `exfat_map_cluster()` to find or allocate clusters, maps sectors into `bh_result`, and handles unwritten areas relative to `valid_size`. Page-cache and direct-I/O operations wrap generic block helpers around this mapper. Lookup construction calls `exfat_build_inode()`, reuses an existing inode by `i_pos` if present, or initializes a new inode and inserts it into hashes.

## Dependencies

This file depends on generic block mapping/mpage/direct-I/O helpers, buffer heads, writeback, random generation, inode versioning, FAT/cache/allocation helpers, directory dentry-set APIs, misc time helpers, and VFS inode/page-cache APIs.

## Integration points

`namei.c` calls `exfat_build_inode()` and hash helpers during lookup/create/rename/unlink. `file.c` relies on the address-space operations for reads, writes, mmap, truncate-page zeroing, and direct I/O. `dir.c` operation tables are assigned for directory inodes, and `file.c` operation tables are assigned for regular files.

## Risks

Block mapping must not expose unwritten data when `valid_size < i_size`. Allocation inside `exfat_map_cluster()` can convert no-FAT-chain files to FAT-chain files, requiring consistent flag updates. Hashing by `i_pos` must be updated on rename/move and removed on unlink/evict. Eviction of unlinked inodes truncates clusters, so it must avoid racing stale cache entries. Writeback skips deleted dentries intentionally to avoid resurrecting removed metadata.

## Test/build signals

Test signals include buffered read/write, readahead across `valid_size`, direct I/O read/write, mmap write, bmap, lookup alias reuse, rename changing `i_pos`, unlink followed by evict, and writeback of timestamps/sizes. Build signals include address-space operation field names such as `.direct_IO`, `.read_folio`, and `.readahead`.
