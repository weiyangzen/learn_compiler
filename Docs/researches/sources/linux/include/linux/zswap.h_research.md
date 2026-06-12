# Research: sources/linux/include/linux/zswap.h

## Purpose

This header defines the kernel zswap interface visible to swap, memory-management, and memcg code. It provides the active API when `CONFIG_ZSWAP` is enabled and zero-cost or simple fallback stubs when the feature is disabled.

## Important APIs/Data Structures

- `extern atomic_long_t zswap_stored_pages`: exported counter for pages currently held by zswap.
- Forward declaration `struct lruvec`: lets the header declare LRU-vector integration without pulling in the complete type.
- `struct zswap_lruvec_state`: enabled-only per-LRU-vector state containing `nr_disk_swapins`, an atomic counter used to penalize shrinker behavior after zswap misses cause disk swapins.
- Enabled APIs: `zswap_total_pages()`, `zswap_store()`, `zswap_load()`, `zswap_invalidate()`, `zswap_swapon()`, `zswap_swapoff()`, `zswap_memcg_offline_cleanup()`, `zswap_lruvec_state_init()`, `zswap_folio_swapin()`, `zswap_is_enabled()`, and `zswap_never_enabled()`.
- Disabled stubs: matching inline definitions return conservative values such as store failure, load `-ENOENT`, successful swapon, disabled status, and no-op cleanup/init/invalidate hooks.

## Control Flow

When zswap is enabled, swapout paths can call `zswap_store()` with a `folio`; swapin paths can call `zswap_load()` and then notify with `zswap_folio_swapin()`. Swap device lifecycle code calls `zswap_swapon()` and `zswap_swapoff()`. Entry invalidation uses `zswap_invalidate()`, memcg teardown uses `zswap_memcg_offline_cleanup()`, and LRU-vector setup calls `zswap_lruvec_state_init()`.

When zswap is disabled at build time, the same callers compile against inline stubs. The control flow collapses to normal swap behavior because stores always fail, loads report missing entries, and lifecycle/cleanup hooks do nothing.

## Dependencies

The header includes `linux/types.h` and `linux/mm_types.h`. Its function signatures depend on kernel memory-management types including `struct folio`, `swp_entry_t`, `struct mem_cgroup`, `struct lruvec`, and `atomic_long_t`. `-ENOENT` is used by the disabled `zswap_load()` stub, so users must compile in the normal kernel include environment where error constants are available.

## Integration Points

The file is a configuration boundary for zswap. Callers can use the same function names regardless of `CONFIG_ZSWAP`, which avoids scattering preprocessor checks through swap and reclaim code. The `zswap_lruvec_state` structure integrates zswap-specific shrinker accounting into per-LRU-vector state, while the memcg cleanup hook connects zswap lifetime to memory-cgroup offline handling.

## Risks

- Disabled stubs intentionally hide zswap behavior; tests must cover both enabled and disabled builds.
- Callers must handle `zswap_store()` returning `false` and `zswap_load()` returning `-ENOENT`; those outcomes are normal when disabled or on misses.
- The `nr_disk_swapins` accounting is atomic and subtractive in shrinker logic, so incorrect initialization or missed updates can bias reclaim decisions.
- `zswap_never_enabled()` differs from `zswap_is_enabled()`: disabled builds always report true for never-enabled, while enabled builds may distinguish runtime state.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_ZSWAP`. Disabled-build tests should confirm all stubs inline and preserve normal swap behavior. Enabled-build tests should exercise store/load/invalidate paths, swap device lifecycle, memcg offline cleanup, LRU-vector state initialization, and accounting around disk swapins after zswap misses.
