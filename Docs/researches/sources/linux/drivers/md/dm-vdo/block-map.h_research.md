# Research: sources/linux/drivers/md/dm-vdo/block-map.h

## Purpose

This header defines the public block-map contract for dm-vdo. It describes the logical-to-physical mapping architecture, exposes the block-map/page-cache data structures, and declares the APIs used by data I/O, recovery, admin, traversal, and statistics code.

## Important APIs/Data Structures

- `struct block_map` is the top-level mapping object. It carries persistent geometry (`root_origin`, `root_count`, `entry_count`, `nonce`), journal links, current and next forests for growth, and per-zone state.
- `struct block_map_zone` owns a logical-zone thread, admin state, dirty lists, page cache, active lookup count, page-load lock map, VIO pool, flusher, and generation counters.
- `struct vdo_page_cache` and `struct page_info` describe the cached leaf-page subsystem, including LRU/free/outgoing lists, outstanding I/O counters, wait queues, statistics, and per-page recovery locks.
- `struct vdo_page_completion` is the asynchronous handle callers use to acquire and later release a cached block-map page.
- `struct tree_page`, `enum block_map_page_type`, and `struct dirty_lists` support in-memory interior-tree metadata and era-based dirty tracking.
- Key APIs include `vdo_find_block_map_slot`, `vdo_get_mapped_block`, `vdo_put_mapped_block`, `vdo_update_block_map_page`, `vdo_get_page`, `vdo_request_page_write`, `vdo_decode_block_map`, `vdo_record_block_map`, and `vdo_prepare_to_grow_block_map`.

## Control Flow

- Callers locate a logical block by invoking `vdo_find_block_map_slot()` on the appropriate logical-zone thread. The result is stored in the requesting `data_vio`'s tree lock and block-map slot fields.
- Mapping reads call `vdo_get_mapped_block()`, which fetches the leaf page through a `vdo_page_completion`, decodes the entry, and resumes the `data_vio`.
- Mapping writes call `vdo_put_mapped_block()`, which fetches a writable leaf page, updates the encoded entry, marks the page dirty, and queues writeback as needed.
- Admin startup calls `vdo_decode_block_map()` to build zones, forests, page caches, dirty lists, and VIO pools from persistent state.
- Growth is two-phase: `vdo_prepare_to_grow_block_map()` creates `next_forest`/`next_entry_count`, `vdo_grow_block_map()` installs them, and `vdo_abandon_block_map_growth()` discards prepared state.

## Dependencies

- Uses kernel lists and VDO helper types from `numeric.h`, `types.h`, `encodings.h`, `statistics.h`, `vio.h`, `completion.h`, `wait-queue.h`, `admin-state.h`, and `int-map.h`.
- The inline `vdo_convert_maximum_age()` relies on recovery-journal entry constants to preserve write-era behavior across journal format changes.
- `struct data_vio`, `struct vdo`, `struct recovery_journal`, and `struct block_map_page` are integration types supplied by neighboring VDO modules.

## Integration Points

- `data-vio.h` embeds `struct vdo_page_completion` and `struct tree_lock`-compatible slot state, then calls block-map APIs during read/write/discard workflows.
- Recovery code uses `vdo_initialize_block_map_from_journal()`, `vdo_advance_block_map_era()`, and traversal APIs to rebuild or verify metadata.
- Admin state integration is exposed by `vdo_drain_block_map()` and `vdo_resume_block_map()`.
- On-disk state is exchanged through `struct block_map_state_2_0` returned by `vdo_record_block_map()`.
- Operational telemetry is exposed through `vdo_get_block_map_statistics()`.

## Risks

- The header exposes concrete internal structures, so consumers can accidentally depend on layout or mutate fields that should be zone-local.
- Page completions require a strict acquire/release discipline. Forgetting `vdo_release_page_completion()` leaves cache pages busy and can cause pressure or deadlock.
- Comments specify thread ownership rules; violating them breaks the lock-free zone design.
- The forest and cache structures encode assumptions about `VDO_BLOCK_MAP_TREE_HEIGHT`, root count, and page size. Geometry changes must stay consistent with constants and encoding layout.

## Test/Build Signals

- Build signal: any mismatch in cross-module type declarations, enum values, or inline helper assumptions should surface when compiling `block-map.c`, `data-vio.c`, recovery, and admin users.
- Runtime signal: block-map statistics should remain internally consistent across cache reads, writes, discards, flushes, and drains.
- Behavioral signal: startup/decode, shutdown/drain, growth, recovery-journal replay, read-only rebuild, and normal data-vio mapping updates exercise distinct API surfaces from this header.
- Failure signal: assertion logs around completion type, dirty page accounting, or cache state usually indicate a caller violated the header's ownership and lifecycle contract.
