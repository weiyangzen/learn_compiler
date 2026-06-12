# Research: sources/linux/mm/swap.h

## Purpose

`swap.h` is the private MM swap interface shared by swap allocation, swap cache, swap I/O, and swapin readahead code. It defines cluster geometry, per-cluster metadata, cluster locking helpers, core folio swap-slot APIs, swap cache APIs, readahead entry points, and no-op stubs when `CONFIG_SWAP` is disabled.

## Important APIs/Data Structures

- Cluster sizing: `SWAPFILE_CLUSTER` is `HPAGE_PMD_NR` under `CONFIG_THP_SWAP`, otherwise 256; `swap_entry_order(order)` preserves large-order entries only for THP swap.
- `struct swap_cluster_info` contains a cluster spinlock, used-slot count, list flag, order ownership, RCU-protected swap table pointer, optional count overflow table, and list node.
- `enum swap_cluster_flags` encodes off-list, free, nonfull, fragment, full, and discard states; values up to `CLUSTER_FLAG_USABLE` are allocatable.
- Device/cluster helpers: `__swap_type_to_info()`, `__swap_entry_to_info()`, `__swap_offset_to_cluster()`, `__swap_entry_to_cluster()`, `swap_cluster_lock()`, `swap_cluster_get_and_lock()`, and IRQ variants.
- Core slot APIs: `folio_alloc_swap()`, `folio_dup_swap()`, `folio_put_swap()`, `__swap_cluster_free_entries()`, and `swap_retry_table_alloc()`.
- Swap cache APIs: `swap_cache_has_folio()`, `swap_cache_get_folio()`, `swap_cache_get_shadow()`, `swap_cache_alloc_folio()`, `__swap_cache_add_folio()`, `__swap_cache_del_folio()`, and `__swap_cache_replace_folio()`.
- I/O and readahead APIs: `swap_read_folio()`, `swap_writeout()`, `swap_cluster_readahead()`, `swapin_readahead()`, `swapin_folio()`, and `swap_update_readahead()`.

## Control Flow

The header makes cluster locking the central synchronization model. Callers first stabilize a swap device through a reference, a locked swap-cache folio, a page-table lock, or an equivalent higher-level lock. They then resolve a swap entry to `swap_info_struct` and `swap_cluster_info`, lock the cluster, and manipulate the per-cluster swap table through helpers in `swap_table.h`.

For folio swapout, the contract is: `folio_alloc_swap()` allocates slots and pins them through swap cache without increasing swap count; `folio_dup_swap()` increments slot counts as page-table swap entries are installed; `folio_put_swap()` decrements those counts when references are removed. Locked folios in swap cache pin their slots and imply that the backing cluster remains valid.

For swapin, the cache helpers resolve whether a slot has a cached folio or shadow, allocate and add a new swap-cache folio if needed, and trigger disk read/readahead paths. The helper `folio_matches_swap_entry()` verifies that a locked folio still represents a requested entry, especially important for large folios where the folio start entry is aligned down.

When `CONFIG_SWAP` is disabled, the same names remain available as stubs returning failure, false, or NULL. This lets callers compile without scattering preprocessor conditionals across unrelated MM code.

## Dependencies

The header depends on `linux/swapops.h` for `swp_entry_t` layout, block I/O types for swap I/O callbacks, `struct swap_info_struct` from public swap headers, folio locking and swap-cache flags, and `struct swap_cluster_info` consumers in `swapfile.c`, `swap_state.c`, and `swap_table.h`.

## Integration Points

`swapfile.c` owns allocation, freeing, device lifecycle, and cluster list management using `struct swap_cluster_info`. `swap_state.c` owns swap-cache lookup/add/delete/readahead using the cache declarations. `page_io.c` supplies the I/O functions declared here. Fault, reclaim, migration, hibernation, zswap, memcg, and page-table code use these APIs to coordinate slot lifetimes with folio and PTE lifetimes.

## Risks

- Most helpers require valid entries and a stabilized swap device; using `__swap_entry_to_info()` directly without protection can race swapoff.
- Cluster locks are process-context only for swap-cache mutation; the helper warns if called outside task context.
- Folio-based cluster locking assumes the folio is locked and in swap cache so the swap entry cannot change underneath the caller.
- Large folio swap entries must stay within one cluster and be aligned by folio size; mismatches can corrupt adjacent slot state.
- The `CONFIG_SWAP=n` stubs often return success-like no-ops for void paths, so callers must still handle unavailable swap behavior.

## Test/Build Signals

Build signals include `CONFIG_SWAP=y/n`, `CONFIG_THP_SWAP=y/n`, and hibernation or zswap configurations that exercise declared APIs. Runtime signals include lockdep cleanliness for cluster locks, no warnings from zeroed `percpu_ref` checks during swapoff races, correct large-folio alignment behavior in `folio_matches_swap_entry()`, swap-cache lookups finding only stable locked folios, and graceful build behavior when swap support is disabled.
