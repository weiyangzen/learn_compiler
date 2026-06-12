# Research: sources/linux/include/linux/slab.h

## Purpose
This header defines the generic kernel slab allocation API: cache creation/destruction, object allocation/freeing, kmalloc/kzalloc/kcalloc/krealloc/kvmalloc families, slab flags, cache sizing, alignment contracts, memcg charging, bulk operations, NUMA variants, type-safe allocation macros, and RCU free barriers.

## Important APIs/Data Structures
Key types and constants include `enum _slab_flag_bits`, `slab_flags_t` flag macros (`SLAB_HWCACHE_ALIGN`, `SLAB_TYPESAFE_BY_RCU`, `SLAB_ACCOUNT`, `SLAB_RECLAIM_ACCOUNT`, debug flags, KFENCE/KASAN flags), `struct kmem_cache_args`, `enum kmalloc_cache_type`, `kmem_buckets`, `kmalloc_caches`, `ZERO_SIZE_PTR`, `ZERO_OR_NULL_PTR`, `KMALLOC_*` size/shift limits, and alignment macros (`ARCH_KMALLOC_MINALIGN`, `ARCH_SLAB_MINALIGN`).

Important APIs include cache creation wrappers (`kmem_cache_create()`, `KMEM_CACHE()`, `KMEM_CACHE_USERCOPY()`), cache lifecycle (`kmem_cache_destroy()`, `kmem_cache_shrink()`), object allocation/free (`kmem_cache_alloc*()`, `kmem_cache_free*()`, bulk and sheaf APIs), generic allocation (`kmalloc()`, `kmalloc_node()`, `kzalloc()`, `kcalloc()`, `krealloc()`, `kmalloc_array()`), virtual fallback allocation (`kvmalloc()`, `kvzalloc()`, `kvcalloc()`, `kvrealloc()`, `kvfree()`), caller-tracking variants, and `kmalloc_size_roundup()`.

## Control Flow
Cache users create a `kmem_cache` with explicit object size, flags, and optional `kmem_cache_args`, then allocate/free objects from that cache. Generic `kmalloc()` first uses compile-time constant size checks when possible: large requests go to page allocator backed functions, while cache-sized requests select a kmalloc cache index and type from GFP flags and the call site. Array helpers guard multiplication overflow before delegating to kmalloc or kvmalloc. `kvmalloc()` families fall back to vmalloc-style allocation for larger or fragmented requests, and matching `kvfree()` handles both kmalloc and vmalloc storage.

## Dependencies
The header depends on bug/warn helpers, cacheline definitions, GFP flags, overflow helpers, RCU, workqueues, percpu refs, cleanup helpers, hash helpers, KASAN, optional memcg, zone DMA, KFENCE, KASAN generic, SLUB tiny, random kmalloc caches, slab buckets, and allocator profiling hooks via `alloc_hooks()`.

## Integration Points
Almost all kernel subsystems include this API for memory allocation. Subsystem-specific caches use `kmem_cache_create()` or `KMEM_CACHE()`, network and filesystem code rely on GFP semantics, memcg uses `SLAB_ACCOUNT`/`kmem_cache_charge()`, debugging uses slab flags and `kmem_dump_obj()`, and typed allocation macros provide safer allocation of objects and flexible arrays.

## Risks
Misusing `SLAB_TYPESAFE_BY_RCU` can create type confusion or use-after-free because object memory can be reused before an RCU grace period ends. Incorrect GFP flags can sleep in atomic context, bypass accounting, or allocate from unsuitable DMA/reclaimable caches. Size arithmetic without overflow checks can under-allocate; mismatching `kfree()`/`kvfree()` style lifetimes can leak or corrupt memory. Cache flag and alignment changes have global performance and ABI-like effects on object layout.

## Test/Build Signals
Build across SLUB tiny/full, memcg on/off, KASAN/KFENCE/debug object options, DMA zone options, and random kmalloc caches. Runtime signals include slab allocator selftests, KASAN/KFENCE reports, kmemleak output, memcg accounting tests, `kmalloc_size_roundup()` behavior, bulk allocation/free tests, and boot stability with early/late slab initialization.
