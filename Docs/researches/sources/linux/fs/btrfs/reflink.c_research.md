# Research: sources/linux/fs/btrfs/reflink.c

## Purpose
This file implements Btrfs reflink clone and dedupe file-range remapping. It validates VFS remap requests, flushes and waits for ordered extents, handles inline extent cloning or copying, replaces destination file extents with shared source extents or holes, updates inode metadata, coordinates send/dedupe state, invalidates stale page cache, and performs sync writes when required.

## Important APIs/Data Structures
- Public entry point: `btrfs_remap_file_range()`.
- Main clone helpers are `btrfs_clone_files()`, `btrfs_clone()`, `clone_copy_inline_extent()`, `copy_inline_to_page()`, and `clone_finish_inode_update()`.
- Dedupe helpers are `btrfs_extent_same()` and `btrfs_extent_same_range()`, with requests chunked by `BTRFS_MAX_DEDUPE_LEN` (`16M`).
- Preparation and locking helpers include `btrfs_remap_file_range_prep()`, `btrfs_double_mmap_lock()`, `btrfs_double_mmap_unlock()`, and `file_sync_write()`.
- Important Btrfs structures include `struct btrfs_inode`, `struct btrfs_root`, `struct btrfs_path`, `struct btrfs_trans_handle`, `struct btrfs_drop_extents_args`, and `struct btrfs_replace_extent_info`.

## Control Flow
`btrfs_remap_file_range()` rejects shutdown filesystems and unsupported flags, then locks either one inode or both source/destination inodes plus their mmap locks. It calls `btrfs_remap_file_range_prep()` to enforce Btrfs-specific constraints: clone targets must not be readonly, source/destination encryption state must match, NODATASUM policy must match, NOCOW source writes are flushed, ordered extents in both ranges complete, and generic VFS remap checks run.

For clone operations, `btrfs_clone_files()` may expand the destination with holes when cloning beyond EOF, waits for affected ordered extents, locks the destination extent range, calls `btrfs_clone()`, invalidates destination page cache for the remapped range, and balances dirty btree state.

`btrfs_clone()` walks source `BTRFS_EXTENT_DATA_KEY` items from the requested source offset. It handles overlapping leading extents, implicit holes with `NO_HOLES`, regular/prealloc extents, and inline extents. Regular and prealloc extents are clipped to the requested range and installed in the destination through `btrfs_replace_file_extents()`. Tail implicit holes are punched/replaced after the walk. After each extent replacement it updates `last_reflink_trans`, destination size/timestamps/version as needed, and inode items through `clone_finish_inode_update()`.

Inline extents need special handling. `clone_copy_inline_extent()` can replace a destination inline extent at offset zero when legal; otherwise it copies inline data into a destination folio through `copy_inline_to_page()`. That helper reserves delalloc space, creates/locks the folio, maps and marks the range delalloc/dirty, decompresses inline data if needed, zero-fills the rest of the sector, and temporarily sets `BTRFS_INODE_NO_DELALLOC_FLUSH` to avoid transaction/delalloc deadlocks while range locks are held.

For dedupe, `btrfs_extent_same()` blocks dedupe into roots with send in progress, increments `dedupe_in_progress`, splits large requests into 16 MiB chunks, and calls `btrfs_extent_same_range()`. Each range locks the destination extent range and calls `btrfs_clone()` with `no_time_update=true` after the generic prep path has verified byte equality.

After unlocking, `btrfs_remap_file_range()` fsyncs both source and destination ranges when either file requires synchronous writes.

## Dependencies
This file depends on Linux VFS remap helpers, inode/file locking, fscrypt state checks, folio/page-cache APIs, writeback, and inode version/timestamp helpers. Btrfs dependencies include tree paths and accessors, transactions, extent dropping/replacement, delalloc reservation/release, ordered extent waiting, compression/decompression, subpage folio state, file-item checksums/extent metadata, root send/dedupe counters, sync-file support, and dirty btree balancing.

## Integration Points
- VFS clone/dedupe operations call `btrfs_remap_file_range()`.
- The extent tree is updated through `btrfs_drop_extents()`, `btrfs_insert_empty_item()`, and `btrfs_replace_file_extents()`.
- Delalloc and ordered extent paths are coordinated before and after remap so no stale writeback races extent reference changes.
- Send integration prevents dedupe into a root while send is active and tracks in-progress dedupe.
- Fsync/logging integration uses `last_reflink_trans`, full-sync flags, inode updates, and optional sync-file calls for `O_SYNC`, `O_DSYNC`, or `S_SYNC`.

## Risks
- Inline extent handling is deadlock-prone because it may dirty folios while clone range locks are held and then start transactions. The code uses path release, early i_size updates, and `BTRFS_INODE_NO_DELALLOC_FLUSH` to avoid known deadlocks.
- Reflink must not clone an unaligned EOF block into the middle of another file; this relies partly on `generic_remap_file_range_prep()`.
- NOCOW source writes are flushed at whole-inode granularity before sharing extents because Btrfs backrefs operate at extent granularity, not block granularity.
- Page-cache invalidation after clone can fail if dirty folios remain, so the code waits for ordered extents first.
- Clone/dedupe must keep inode size, bytes accounting, ctime/mtime, inode version, and fsync logging state consistent with the remapped extents and holes.
- Dedupe must not race send on the destination root, and dedupe chunks large ranges to limit lock and operation size.

## Test/Build Signals
- Build signals include linkage with VFS remap helpers, Btrfs transaction/extent replacement APIs, compression support, ordered extent waiting, and sync-file support.
- Clone tests should cover same-file and cross-file reflinks, cloning beyond EOF, holes with and without `NO_HOLES`, regular/prealloc extents, inline extents at offset zero, inline extents copied to nonzero offsets, compressed inline extents, and unaligned EOF behavior.
- Dedupe tests should cover successful identical ranges, mismatched ranges rejected by generic prep, large ranges split at 16 MiB, and roots with send in progress returning `-EAGAIN`.
- Error-path tests should cover readonly clone targets, mismatched encryption state, mismatched NODATASUM flags, shutdown filesystems, unsupported flags, ENOMEM in path/buffer/folio allocation, and page-cache invalidation failure.
- Sync tests should verify that `O_SYNC`, `O_DSYNC`, and `S_SYNC` cause both source and destination ranges to be synced after a successful remap.
