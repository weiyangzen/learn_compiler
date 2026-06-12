# Research: sources/linux/mm/swap_state.c

## Purpose

`swap_state.c` implements swap-cache state and swapin readahead. It provides the synthetic `swap_space` address space, looks up swap-cache folios or shadow entries from per-cluster swap tables, adds/removes/replaces folios in swap cache, frees swap cache when possible, allocates and reads swapin folios, and manages global or VMA-local readahead heuristics.

## Important APIs/Data Structures

- `swap_space` is a synthetic address space with `noop_dirty_folio` and optional `migrate_folio`.
- Readahead state includes `enable_vma_readahead`, `swapin_readahead_hits`, VMA `swap_readahead_info`, and `SWAP_RA_*` bitfield macros.
- Cache lookup APIs: `swap_cache_get_folio()`, `swap_cache_has_folio()`, and `swap_cache_get_shadow()`.
- Cache mutation APIs: `__swap_cache_add_folio()`, `swap_cache_add_folio()`, `__swap_cache_del_folio()`, `swap_cache_del_folio()`, and `__swap_cache_replace_folio()`.
- Allocation/swapin APIs: `swap_cache_alloc_folio()`, `swapin_folio()`, and `read_swap_cache_async()`.
- Readahead APIs: `swap_update_readahead()`, `swap_cluster_readahead()`, and `swapin_readahead()`.
- Optional sysfs attribute: `/sys/kernel/mm/swap/vma_ra_enabled` when `CONFIG_SYSFS` is enabled.

## Control Flow

Lookup reads the relevant cluster entry through `swap_table_get()`. If the table entry encodes a PFN, `swap_cache_get_folio()` converts it to a folio and retries until `folio_try_get()` succeeds. Shadow lookup returns XA_VALUE-format shadow entries and ignores folio/null/bad entries.

Adding a folio to swap cache validates that the folio is locked, swapbacked, and not already in swap cache. `swap_cache_add_folio()` locks the cluster, verifies all slots covered by the folio have nonzero swap count and are not already cached, records any existing shadow, and calls `__swap_cache_add_folio()`. The internal add path stores PFN entries while preserving swap counts, increments folio refs by page count, sets `swapcache`, records `folio->swap`, and updates `NR_FILE_PAGES` and `NR_SWAPCACHE`.

Deleting reverses that state. `__swap_cache_del_folio()` verifies the locked folio matches every covered slot, replaces PFN entries with shadow entries that preserve counts, clears folio swapcache state and stats, and frees slots immediately if no swap counts remain. `swap_cache_del_folio()` wraps locking and drops the swap-cache folio references afterward.

Swapin allocation first checks for an existing cached folio. If no folio exists and the swap entry is still swapped, it allocates an order-0 folio under the VMA NUMA policy and calls `__swap_cache_prepare_and_add()`, which charges memcg if needed, adds the folio, handles workingset refault shadow data, queues it on the LRU, and leaves it locked for I/O. `read_swap_cache_async()` protects the swap device with `get_swap_device()`, allocates/cache-adds the folio, and starts `swap_read_folio()` when allocation was new.

Readahead can be cluster-based or VMA-based. Cluster readahead chooses a power-of-two window from global hit history and reads adjacent swap offsets. VMA readahead computes a window around the fault address, scans PTEs for swap entries, takes references for other swap devices if needed, and queues reads. Both mark non-target folios `readahead`, count `SWAP_RA`, unplug I/O, and drain LRU additions.

## Dependencies

The file depends on `swap_table.h`, private swap helpers from `swap.h`, mempolicy, memcg swapin charging, workingset refault state, block plugging, migration, huge-MM constraints, shmem interactions, page-table swap entry decoding, and swap I/O from page_io. `CONFIG_SYSFS` controls the VMA readahead knob.

## Integration Points

Page-fault swapin paths call `swapin_readahead()` or `read_swap_cache_async()`. `swapfile.c` calls swap-cache helpers while allocating/freeing slots and reclaiming clean cache-only slots. Reclaim and truncation use `free_swap_cache()`, `free_folio_and_swap_cache()`, and `free_pages_and_swap_cache()`. Workingset and memcg code receive shadow/refault and swapin-charge notifications from cache transitions.

## Risks

- Swap-cache mutations require locked folios and locked clusters; missing either can race swapoff, split, or replacement.
- Large folio swapin intentionally returns NULL on cache races so callers can fall back to order-0; treating NULL as simple OOM would be wrong.
- `__swap_cache_del_folio()` can free slots while preserving shadows; count preservation must stay consistent with swapfile free logic.
- VMA readahead scans PTEs locklessly enough to find candidates, so it must revalidate device references and tolerate non-swap entries.
- Readahead hit accounting ignores large folios; extending THP swapin requires new accounting semantics.

## Test/Build Signals

Useful coverage includes swapin faults, swap cache races, zswap/writeback users of `swap_cache_alloc_folio()`, VMA and cluster readahead modes, memcg swapin accounting, and migration-enabled builds. Runtime signals include accurate `show_swap_cache_info()`, no duplicate cache entries, correct `NR_SWAPCACHE` accounting, successful reads for newly allocated folios, `SWAP_RA` and `SWAP_RA_HIT` events under sequential faults, and sysfs toggling of `vma_ra_enabled` when present.
