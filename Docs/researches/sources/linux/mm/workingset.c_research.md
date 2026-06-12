# Research: sources/linux/mm/workingset.c

## Purpose

`workingset.c` implements refault-based workingset detection. It records compact shadow entries when folios are evicted from page cache or swap-backed LRUs, later compares refault distance against active/inactive memory pressure, and speculatively activates refaulted folios that likely belong to the active workingset.

## Important APIs/Data Structures

- Shadow encoding helpers: `pack_shadow()` and `unpack_shadow()` store memcg id, node id, eviction token, and previous workingset state in an xarray value.
- Public workingset hooks: `workingset_age_nonresident()`, `workingset_eviction()`, `workingset_test_recent()`, `workingset_refault()`, `workingset_activation()`, and `workingset_update_node()`.
- LRU generation integration: `lru_gen_eviction()`, `lru_gen_test_recent()`, and `lru_gen_refault()` when `CONFIG_LRU_GEN` is enabled.
- Shadow-node tracking: global `struct list_lru shadow_nodes`, `count_shadow_nodes()`, `scan_shadow_nodes()`, and `shadow_lru_isolate()`.
- Tuning state: `bucket_order[ANON_AND_FILE]` controls timestamp granularity for limited xarray value bits.

## Control Flow

On eviction, `workingset_eviction()` validates that the folio is locked, non-LRU, and unreferenced, then records the current lruvec `nonresident_age` into a shadow entry. It ages nonresident state by the evicted folio size so future refault distance includes inactive-list pressure.

On refault, `workingset_refault()` accounts the refault event, calls `workingset_test_recent()`, and activates the folio if the encoded distance is within the current workingset size. A folio that was previously active carries the workingset bit back and gets refault cost noted. With multi-gen LRU enabled, the same hooks redirect to generation/tier accounting rather than classic refault-distance logic.

Xarray nodes containing only shadow entries are placed on `shadow_nodes` by `workingset_update_node()`. The shrinker counts nodes above a memory-relative limit and isolates reclaimable shadow-only xarray nodes, deleting shadow entries while coordinating xarray, inode, and list_lru locks.

## Dependencies

The file depends on xarray page-cache shadow entries, memcg private ids, lruvec state, folio LRU flags, swap support bits for anon timestamp packing, list_lru, shrinkers, and optional multi-gen LRU state. It uses node and zone accounting through `mod_lruvec_state()` and `mod_lruvec_kmem_state()`.

## Integration Points

Page-cache and swap-cache eviction paths store the returned shadow from `workingset_eviction()`. Fault paths call `workingset_refault()` when they encounter a shadow entry. Reclaim and LRU aging call `workingset_age_nonresident()` and `workingset_activation()`. Xarray node lifecycle calls `workingset_update_node()` to keep the shadow-node LRU accurate. `vmstat.c` exposes the `WORKINGSET_*` counters updated here.

## Risks

Shadow entries are lossy because xarray value bits are limited; `bucket_order` intentionally reduces timestamp precision. Memcg ids can disappear or be recycled, so activation decisions are speculative. Lock ordering in `shadow_lru_isolate()` is delicate because it inverts from list_lru to xarray and inode locks. Old shadow entries can produce false small distances after counter wrap. Multi-gen and classic LRU paths must maintain comparable event accounting.

## Test/Build Signals

Compile-time coverage changes with `CONFIG_LRU_GEN`, `CONFIG_MEMCG`, and swap count width. Runtime signals include `workingset_refault_*`, `workingset_activate_*`, `workingset_restore_*`, `workingset_nodes`, and `workingset_nodereclaim` in `/proc/vmstat`. Shrinker activity should reduce excessive shadow nodes without corrupting page-cache xarrays.
