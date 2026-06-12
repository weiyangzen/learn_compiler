# Research: sources/linux/fs/xfs/libxfs/xfs_rmap.h

## Purpose
`xfs_rmap.h` declares the public reverse-map API and helper functions for owner-info packing, rmap record offset encoding, deferred intents, record queries, owner counting, common owner constants, and optional live update hooks.

## Important APIs and Data Structures
- Owner helpers: `xfs_rmap_ino_bmbt_owner`, `xfs_rmap_ino_owner`, `xfs_rmap_should_skip_owner_update`, `xfs_owner_info_unpack`, and `xfs_owner_info_pack`.
- Offset helpers: `xfs_rmap_irec_offset_pack` and `xfs_rmap_irec_offset_unpack` encode/decode attribute fork, bmbt block, and unwritten flags in the offset field.
- Public operations include `xfs_rmap_alloc`, `xfs_rmap_free`, lookup/insert/get/query APIs, extent intent wrappers, `xfs_rmap_finish_one`, `__xfs_rmap_finish_intent`, `xfs_rmap_lookup_le_range`, `xfs_rmap_compare`, record validation, ownership counting, `xfs_rmap_has_other_keys`, and `xfs_rmap_map_raw`.
- `enum xfs_rmap_intent_type` enumerates map, shared map, unmap, shared unmap, convert, shared convert, alloc, and free operations.
- `struct xfs_rmap_intent` carries deferred operation metadata. `struct xfs_rmap_matches` reports ownership counts. `struct xfs_rmap_update_params` is passed to live hooks.

## Control Flow
Callers construct owner information with inline helpers, enqueue mapping changes via extent wrappers, and deferred processing later calls `xfs_rmap_finish_one`. Direct metadata allocation/free code can call `xfs_rmap_alloc` and `xfs_rmap_free`. Query callers provide typed callbacks and receive validated in-core records.

## Dependencies
The header depends on XFS owner constants, fork identifiers, rmap flag definitions, bmbt records, btree cursors, transactions, groups, and optional hook infrastructure. It forward-declares per-AG and realtime group structures to avoid pulling in implementations.

## Integration Points
This is the main bridge between file block mapping code, allocation metadata owners, deferred rmap item processing, and online consistency tooling. The `XFS_RMAP_OINFO_*` externs standardize owner labels for filesystem metadata such as AG headers, inode btrees, refcount btrees, and CoW staging.

## Risks
Offset packing masks and validates only the permitted high-bit flags; invalid extra bits are treated as corruption by unpacking. Owner helpers must correctly distinguish inode file data from bmbt blocks and attribute fork records. `xfs_rmap_should_skip_owner_update` uses the null owner sentinel, so callers must not accidentally mark real updates as skippable.

## Test and Build Signals
Compile-time coverage should ensure the inline helpers match format constants and that optional live-hook declarations are gated by configuration. Runtime tests should cover owner packing/unpacking, offset flag round trips, deferred intent string mapping, shared and unshared finish paths, and live hook parameter construction when enabled.
