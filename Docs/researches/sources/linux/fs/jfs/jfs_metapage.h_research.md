# Research: sources/linux/fs/jfs/jfs_metapage.h

## Purpose

`jfs_metapage.h` declares the JFS metapage abstraction: a lockable, reference-counted metadata block view backed by a folio. It exposes helper APIs for reading, creating, dirtying, flushing, discarding, holding, forcing, and invalidating metadata pages while preserving journal ordering.

## Important APIs/Data Structures

- `struct metapage` begins with the common logsync prefix (`xflag`, `unused`, `lid`, `lsn`, `synclist`) so it can live on `struct jfs_log` sync lists.
- Core fields include `flag`, `count`, `data`, `index`, `wait`, `folio`, `sb`, `logical_size`, `clsn`, `nohomeok`, and `log`.
- Flag bits include `META_locked`, `META_dirty`, `META_sync`, `META_discard`, `META_forcewrite`, and `META_io`.
- Access macros: `read_metapage()` calls `__get_metapage(..., new=false)`; `get_metapage()` calls it with `new=true`.
- Write helpers: `write_metapage()`, `flush_metapage()`, `discard_metapage()`, `mark_metapage_dirty()`, `force_metapage()`.
- Journal-order helpers: `metapage_nohomeok()`, `_metapage_homeok()`, `metapage_homeok()`, and `metapage_wait_for_io()`.
- Extent invalidation wrappers map PXD/DXD/XAD descriptors to `__invalidate_metapages()`.

## Control Flow

Callers obtain a metapage with `read_metapage()` or `get_metapage()`, mutate `mp->data`, and release it through one of the write/discard paths. `write_metapage()` marks it dirty and releases it for normal writeback. `flush_metapage()` additionally requests synchronous writeout. `discard_metapage()` clears dirty state and marks the metapage unusable before release.

Transactions call `metapage_nohomeok()` when a metadata page must not be written to its home location before the log record is durable. That helper marks the page dirty, takes an extra folio reference, and waits for current writeback. Once commit/map update makes home writes safe, `_metapage_homeok()` or `metapage_homeok()` drops the nohomeok count and releases the extra folio reference.

## Dependencies

The header includes Linux pagemap support and depends on JFS extent macros/types from surrounding headers at inclusion sites. It references `struct jfs_log`, `struct inode`, `struct super_block`, folios, wait queues, and address-space operations.

## Integration Points

- `jfs_metapage.c` implements all declared functions and `jfs_metapage_aops`.
- `jfs_txnmgr.c` uses metapage flags and `nohomeok` helpers for transaction locks and map update ordering.
- `jfs_logmgr.c` uses the logsync prefix when metadata pages are added to or removed from journal sync lists.
- Tree, map, inode, EA, and allocation code outside this subset use the accessor and invalidation macros to manipulate metadata blocks.

## Risks

- The common logsync prefix must remain layout-compatible with `struct logsyncblk`; changing it breaks `log->synclist`.
- Incorrect `nohomeok` balancing leaks folio references or permits unsafe home writeback.
- `discard_metapage()` must be used for freed metadata; otherwise stale dirty metadata could be written after block reuse.
- The inline helpers assume callers understand when a metapage is held versus merely referenced.

## Test/Build Signals

- Header changes should build all JFS users because metapage helpers are widely included.
- Tests should check dirty release, synchronous flush, discard, and invalidation behavior across metadata files.
- Locking tests should stress `metapage_wait_for_io()` and nohomeok transitions with concurrent writeback.
