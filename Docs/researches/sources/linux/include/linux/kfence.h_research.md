# Research: sources/linux/include/linux/kfence.h

## Purpose
This header defines the public KFENCE integration interface for allocators, fault handlers, and slab diagnostics. KFENCE samples heap allocations into a guarded pool to detect out-of-bounds and use-after-free bugs with low overhead.

## Important APIs/Data Structures
`KFENCE_POOL_SIZE`, `__kfence_pool`, `kfence_sample_interval`, `kfence_allocation_key`, and `kfence_allocation_gate` describe the guarded pool and sampling gate. `is_kfence_address()` is the critical fast-path range check.
Allocator hooks include `kfence_alloc_pool_and_metadata()`, `kfence_init()`, `kfence_shutdown_cache()`, `kfence_alloc()`, `kfence_ksize()`, `kfence_object_start()`, `kfence_free()`, and `__kfence_free()`. Fault and diagnostic hooks are `kfence_handle_page_fault()` and `__kfence_obj_info()`.

## Control Flow
Boot code allocates metadata and initializes KFENCE. Allocators call `kfence_alloc()` in their allocation fast path; the static branch and gate usually return `NULL`, and rare samples enter `__kfence_alloc()`. Free paths call `kfence_free()` first and bypass normal freelists when it returns true. Page fault handling calls `kfence_handle_page_fault()` for addresses in the pool.

## Dependencies
The header depends on memory-management types, `struct kmem_cache`, `struct slab`, static keys, atomics, `CONFIG_KFENCE`, optional `CONFIG_PRINTK`, and architecture page-fault integration.

## Integration Points
It is tightly integrated with SLAB/SLUB allocation/free paths, kmem cache teardown, page fault handling, and object-info printing. Disabled builds return null/false/zero so allocator code can compile without KFENCE.

## Risks
`is_kfence_address()` is performance-sensitive and must remain cheap. KFENCE objects must never enter regular allocator freelists. Cache shutdown handling can create zombie allocations whose later use intentionally reports errors. Page-fault handling must not hide non-KFENCE faults.

## Test/Build Signals
Build both `CONFIG_KFENCE=y` and disabled configurations, with and without static-key sampling. Runtime signals include sampled allocations, successful non-KFENCE fallback, reported guard-page faults, correct `ksize`/object-start behavior, and allocator teardown diagnostics.
