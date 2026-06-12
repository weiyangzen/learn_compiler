# Research: sources/linux/mm/zswap.c

## Purpose

`zswap.c` implements zswap, a compressed RAM cache for swap pages. It intercepts swapout, compresses pages into zsmalloc pools, tracks entries by swap slot in xarrays, services swapin by decompression, and writes cold compressed entries back to the real swap device under pressure.

## Important APIs/Data Structures

- Public API: `zswap_is_enabled()`, `zswap_never_enabled()`, `zswap_total_pages()`, `zswap_lruvec_state_init()`, `zswap_folio_swapin()`, `zswap_memcg_offline_cleanup()`, `zswap_store()`, `zswap_load()`, `zswap_invalidate()`, `zswap_swapon()`, and `zswap_swapoff()`.
- Pool state: `struct zswap_pool` owns a `zs_pool`, per-CPU crypto compression contexts, a `percpu_ref`, list membership, and compressor name.
- Entry state: `struct zswap_entry` records swap entry, compressed length, second-chance `referenced` bit, pool, zsmalloc handle, objcg charge, and LRU link.
- Swap lookup: `zswap_trees[MAX_SWAPFILES]` splits each swap type into xarray chunks sized by `ZSWAP_ADDRESS_SPACE_SHIFT`.
- Reclaim state: global `zswap_list_lru`, memcg-aware shrinker, `zswap_next_shrink`, and shrink workqueue.
- Tunables: module parameters `enabled`, `compressor`, `max_pool_percent`, `accept_threshold_percent`, and `shrinker_enabled`.

## Control Flow

Initialization creates the entry cache, CPU hotplug state for per-CPU crypto contexts, shrink workqueue, memcg-aware list_lru, shrinker, and an initial pool if a compressor is available. Compressor changes can create or resurrect pools and make the chosen pool current while retiring the old pool through percpu refs and RCU.

`zswap_store()` validates the locked swapcache folio, checks objcg and global pool limits, gets the current pool, and stores each page in the folio. `zswap_store_page()` allocates metadata, compresses into a per-CPU buffer, allocates zsmalloc storage, stores the entry in the swap-slot xarray, frees any stale entry, charges objcg memory, and links the entry onto the zswap LRU.

`zswap_load()` looks up the swap slot, rejects large folios, decompresses into the locked folio, marks it uptodate and dirty, erases the zswap entry, frees metadata/storage, and unlocks the folio. `zswap_invalidate()` removes a single swap slot entry, while `zswap_swapoff()` frees the xarray chunks after swapoff has invalidated entries.

The shrinker uses a second-chance LRU. Referenced entries are rotated once; cold entries are written back through `zswap_writeback_entry()`, which allocates a swapcache folio, verifies the entry is still the xarray owner, decompresses it, erases zswap state, and calls `__swap_writepage()`.

## Dependencies

This file depends on zsmalloc, crypto acomp, per-CPU CPU hotplug callbacks, swap cache/device APIs, xarray, memcg and objcg accounting, list_lru, shrinkers, folios, workqueues, debugfs, and VM event counters.

## Integration Points

Swapout paths call `zswap_store()`, swapin paths call `zswap_load()`, and swap-slot lifecycle calls `zswap_invalidate()`, `zswap_swapon()`, and `zswap_swapoff()`. Memcg lifecycle calls `zswap_memcg_offline_cleanup()`. `vmstat.c` exposes `ZSWPIN`, `ZSWPOUT`, and `ZSWPWB`; debugfs exposes zswap counters and pool size.

## Risks

Correctness hinges on swap-slot ownership in the xarray: writeback must revalidate the pointer after dropping LRU locks. Pool lifetime is protected by percpu refs and RCU, so pool list manipulation must preserve reference ordering. Compression fallback stores incompressible pages uncompressed only when writeback is enabled. Large folios are explicitly unsupported on load. Global pool-limit state triggers asynchronous shrinking, so store failures can depend on reclaim progress. Memcg offlining races require careful cursor cleanup.

## Test/Build Signals

Build coverage depends on `CONFIG_ZSWAP`, `CONFIG_ZSWAP_DEFAULT_ON`, `CONFIG_ZSWAP_SHRINKER_DEFAULT_ON`, `CONFIG_MEMCG`, `CONFIG_DEBUG_FS`, zsmalloc, and crypto compressors. Runtime signals include `/sys/module/zswap/parameters/*`, debugfs `zswap/*`, `/proc/vmstat` events `zswpin`, `zswpout`, `zswpwb`, and rejection/decompression counters.
