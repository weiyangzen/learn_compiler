# Research: sources/linux/mm/kfence/core.c

## Purpose
`core.c` implements the KFENCE guarded allocator and fault-handling runtime. It allocates and initializes the guarded pool, samples slab allocations into guarded pages, manages metadata and canaries, protects/unprotects guard/object pages, handles frees and RCU-delayed frees, exposes debugfs state, and classifies KFENCE page faults.

## Important APIs and Data Structures
- Global state: `kfence_enabled`, `kfence_sample_interval`, `__kfence_pool`, `kfence_metadata`, `kfence_freelist`, `kfence_allocation_key`, and `kfence_allocation_gate`.
- Module parameters: `kfence.sample_interval`, `skip_covered_thresh`, `burst`, `deferrable`, and `check_on_panic`.
- Allocation/free APIs: `__kfence_alloc()`, `__kfence_free()`, `kfence_ksize()`, `kfence_object_start()`, and `kfence_shutdown_cache()`.
- Initialization APIs: `kfence_alloc_pool_and_metadata()`, `kfence_init()`, late enabling through `kfence_enable_late()`, and debugfs setup.
- Fault API: `kfence_handle_page_fault()`.
- Metadata and accounting: `struct kfence_metadata`, `enum kfence_object_state`, `struct kfence_track`, counters, and the allocation-coverage counting Bloom filter.

## Control Flow
Early boot reserves the KFENCE pool and metadata unless disabled or incompatible with KASAN hardware tags. `kfence_init_pool()` marks object pages as slab pages, protects guard pages, initializes per-object metadata, randomizes the freelist, and publishes `kfence_metadata` only after successful setup. `kfence_init_enable()` starts the allocation-gate delayed work and enables the static branch or always-on key.

Sampling is controlled by `toggle_allocation_gate()`, which periodically opens the allocation gate. `__kfence_alloc()` rejects oversized, incompatible-zone, DMA, and `SLAB_SKIP_KFENCE` allocations, consumes the gate, optionally skips already-covered allocation stacks, and calls `kfence_guarded_alloc()`. The guarded allocator removes metadata from the freelist, chooses left/right placement, records stack state, sets slab fields, writes canaries, initializes memory/constructors, and updates counters.

`__kfence_free()` maps the address to metadata and either defers RCU-safe cache frees or calls `kfence_guarded_free()`. Freeing validates the object, reports invalid frees, restores protection after prior out-of-bounds faults, records free stack, updates coverage, checks canaries, optionally zeros memory, protects the object page to catch use-after-free, and returns metadata to the freelist unless it is a zombie cache shutdown allocation.

`kfence_handle_page_fault()` recognizes pool faults. Redzone pages are reported as out-of-bounds against the nearest allocated neighbor; object-page faults are reported as use-after-free. The selected page is temporarily unprotected so reporting or continued execution can proceed according to the fault policy returned by `report.c`.

## Dependencies
The file depends on architecture page-protection hooks from `<asm/kfence.h>`, slab internals, memblock and contiguous/buddy allocation, debugfs, delayed work/static keys, panic/reboot notifiers, stack tracing, jhash/random, KCSAN scoped assertions, KASAN enabled checks, memcg object extensions, RCU, kmemleak, and report helpers from `kfence.h`.

## Integration Points
- Slab allocation/free slow paths call `__kfence_alloc()` and `__kfence_free()`.
- Page fault handlers call `kfence_handle_page_fault()` for addresses inside `__kfence_pool`.
- Cache destruction calls `kfence_shutdown_cache()` to convert live guarded objects into zombie allocations and clear destroyed cache pointers.
- Debugfs exposes `/sys/kernel/debug/kfence/stats` and `objects`.
- Panic notifier can check all live canaries before panic if `check_on_panic` is set.

## Risks
- Metadata locking is delicate: allocation uses a trylock to avoid printk/allocation/report recursion, and report paths also hold metadata locks.
- Guard-page protection failures disable KFENCE through `KFENCE_WARN_ON()`.
- Coverage filtering is probabilistic; false positives can skip useful allocations when the pool is mostly occupied.
- Cache shutdown races are handled by lockless checks plus rechecks; changing state/cache ordering can cause stale cache use or missed zombie conversion.
- Page-fault classification is approximate near redzones and can race with allocation/free reuse.

## Test/Build Signals
- Build with `CONFIG_KFENCE`, `CONFIG_KFENCE_STATIC_KEYS`, `CONFIG_KFENCE_KUNIT_TEST`, `CONFIG_MEMCG`, `CONFIG_CONTIG_ALLOC`, and stress fault options where relevant.
- KUnit should pass out-of-bounds, use-after-free, invalid free, canary corruption, bulk free/allocation, RCU cache, `krealloc()`, and init-on-free cases.
- Runtime signals include debugfs counters, periodic allocation sampling, expected `KFENCE_ERROR_*` reports, and proper disable/re-enable behavior through `kfence.sample_interval`.
