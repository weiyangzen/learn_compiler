# Research: sources/linux/fs/xfs/libxfs/xfs_exchmaps.c

## Purpose

`xfs_exchmaps.c` implements exchange-range support for swapping physical mappings between two inode forks. It schedules exchanges as deferred work, finds mapping pairs to exchange, performs one transactional exchange step at a time, estimates reservation and extent-count impact before execution, and performs post-operation cleanup such as shortform conversion and reflink flag adjustment.

## Important APIs And Data Structures

- `xfs_exchmaps_intent_cache` backs allocation of `struct xfs_exchmaps_intent`.
- `struct xfs_exchmaps_adjacent` caches mappings adjacent to simulated exchange records for extent-count estimation.
- `xfs_exchmaps_check_forks` rejects missing forks and local-format forks.
- `xfs_exchmaps_find_mappings` walks both files to find the next non-identical mapping pair to exchange.
- `xfs_exchmaps_one_step` unmaps both records, swaps logical offsets, remaps them into opposite inodes, updates quota, and advances intent state.
- `xfs_exchmaps_finish_one` is the deferred-operation worker that executes one mapping step or one post-operation cleanup phase and returns `-EAGAIN` when another transaction is required.
- `xfs_exchmaps_estimate` and `xfs_exchmaps_estimate_overhead` compute exchanged block counts, exchange count, extent-count deltas, bmbt/rmapbt overhead, and reservation blocks.
- `xfs_exchmaps_init_intent`, `xfs_exchange_mappings`, `xfs_exchmaps_ensure_reflink`, and `xfs_exchmaps_upgrade_extent_counts` prepare and schedule operations.
- Post-operation helpers include `xfs_exchmaps_attr_to_sf`, `xfs_exchmaps_dir_to_sf`, `xfs_exchmaps_link_to_sf`, and reflink flag clear/set helpers.

## Control Flow

Scheduling starts in `xfs_exchange_mappings`. It asserts both inodes are ILOCKed, rejects empty requests, creates an intent from the request, adds deferred work, ensures reflink flags are conservative before remapping, and upgrades extent counters if the filesystem supports large counts.

Deferred execution enters `xfs_exchmaps_finish_one`. If blockcount remains, it calls `xfs_exchmaps_find_mappings`; if a differing mapping pair is found, `xfs_exchmaps_one_step` updates quota, removes both bmbt records, swaps their logical offsets, maps each record into the opposite inode, updates on-disk sizes as needed to avoid post-EOF mapped extents during recovery, and advances the cursor. If the exchange range is finished and `XFS_EXCHMAPS_SET_SIZES` is set, it swaps final disk sizes. If mapping work is done but cleanup flags remain, it converts inode2 back to shortform where possible and clears reflink flags requested at intent creation. Error injection via `XFS_ERRTAG_EXCHMAPS_FINISH_ONE` can force `-EIO`; otherwise unfinished work returns `-EAGAIN` for another transaction.

Mapping search reads one mapping from inode1 at the current offset, optionally skips unwritten or hole mappings when `XFS_EXCHMAPS_INO1_WRITTEN` permits, reads the corresponding inode2 mapping for the same length, clamps both to the shorter mapping, and skips identical physical mappings if their state matches. Mismatched states for identical physical blocks mark both forks sick and return corruption.

Estimation creates a temporary intent and simulates the same mapping walk. For each exchange, it accumulates real data or realtime blocks, tracks exchange count, reads right-adjacent mappings, estimates how removing the current record and adding the new record changes extent counts, then pretends the swap happened for the next iteration. It validates extent counter headroom and then adds conservative bmbt and rmapbt reservation overhead.

## Dependencies

This file depends on bmap read/map/unmap APIs, deferred operation infrastructure, inode and transaction logging, quota accounting, reflink and CoW fork helpers, rmap/realtime geometry, error injection tags, tracepoints, attr conversion helpers, dir2 shortform conversion helpers, and remote symlink helpers.

## Integration Points

Exchange mappings integrates with log intent/deferred item infrastructure through `xfs_exchmaps_defer_add` and repeated `finish_one` calls. It interacts with quota accounting when real extents move between inodes, with reflink/rmap behavior by setting flags before exchange and optionally clearing them after full-file swaps, and with directory/attribute/symlink code by attempting to restore inode2 to shortform after exchanging into it.

## Risks

Mapping walks assume callers have flushed page cache and hold inode locks, so delalloc or missing mappings are treated as internal errors. Size updates before mapping past EOF are critical for log recovery correctness. Estimation is conservative but complex: bad merge simulation can under-reserve blocks or miss extent-counter overflow. Reflink flag exchange is only valid for full under-EOF mapping swaps; partial exchanges must retain conservative flags. Post-operation shortform conversions touch attr, directory, and symlink formats and can fail after mapping work has completed, requiring deferred retries or error propagation.

## Test And Build Signals

Build signals include the intent cache lifecycle, flag overlap assertions, and successful linkage to bmap, quota, attr, dir2, symlink, and deferred item helpers. Runtime signals should include data-fork and attr-fork exchange, full-file size swaps, partial range swaps, identical mapping skips, unwritten/hole skip behavior with `XFS_EXCHMAPS_INO1_WRITTEN`, realtime extent-size cases, reflink flag preparation/cleanup, large extent count upgrades, post-exchange shortform conversion, and log recovery replay of unfinished intents. Error-injection tests should trigger `XFS_ERRTAG_EXCHMAPS_FINISH_ONE`, reduced max extent counts, reservation failures, and corruption on identical physical mappings with different states.
