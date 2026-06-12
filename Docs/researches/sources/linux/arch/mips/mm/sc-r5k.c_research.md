# Research: sources/linux/arch/mips/mm/sc-r5k.c

## Purpose
Implements R5000 secondary-cache management. It probes the cache size from Config, invalidates by page granularity for DMA, and toggles the secondary cache enable bit.

## Important APIs/data structures
- `blast_r5000_scache()` invalidates the full secondary cache in `SC_PAGE` increments.
- `r5k_dma_cache_inv_sc()` invalidates either the entire cache or page-aligned chunks covering a DMA range.
- `r5k_sc_enable()` and `r5k_sc_disable()` wrap Config-bit changes with interrupt masking and cache blasts.
- `r5k_sc_probe()` derives `scache_size` from `R5K_CONF_SS` unless `CONF_SC` says no secondary cache.
- `r5k_sc_ops` is the published `bcache_ops`, installed by `r5k_sc_init()`.

## Control flow
Initialization probes for cache presence and size, prints the geometry, enables the secondary cache, and registers the ops table. Range invalidation checks for zero-length misuse, falls back to a whole-cache blast for large spans, and otherwise rounds the range to secondary-cache page boundaries because the hardware cannot invalidate less than a page.

## Dependencies
Uses MIPS Config register helpers, cache operation macros, and the generic bcache interface. It assumes R5000 cache line and page geometry constants defined locally.

## Integration points
Another platform/CPU-specific provider for global `bcops`. Higher layers call its invalidate/writeback functions through the architecture cache-maintenance abstraction.

## Risks
The implementation assumes the documented page-granularity limitation and fixed 32-byte line size. If a derivative core differs, partial DMA invalidation could be wrong. Both invalidate and writeback-invalidate share the same implementation, which is conservative but not finely tuned.

## Test/build signals
Runtime `printk()` during probe is the clearest signal. Coverage comes from R5000 boot and DMA workloads rather than dedicated tests.
