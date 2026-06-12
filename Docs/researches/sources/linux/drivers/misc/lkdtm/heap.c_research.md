# Research: sources/linux/drivers/misc/lkdtm/heap.c

## Purpose
This LKDTM category exercises heap, slab, vmalloc, buddy allocator, KFENCE, and init-on-alloc/free hardening behavior. It intentionally performs overflows, use-after-free accesses, double frees, cross-cache frees, and invalid slab frees.

## Important APIs/Data Structures
The file uses three `kmem_cache` instances: `double_free_cache`, `a_cache`, and `b_cache`. Tests call `kmalloc()`, `kfree()`, `vzalloc()`, `vfree()`, `__get_free_page()`, `free_page()`, `kmem_cache_alloc()`, `kmem_cache_free()`, `is_kfence_address()`, and `cond_resched()`.

## Control Flow
`lkdtm_heap_init()` creates dedicated non-mergeable caches; `lkdtm_heap_exit()` destroys them. The registered crashtypes cover linear overflows, slab/buddy read/write-after-free, KFENCE read-after-free sampling, initialization checks, double free, cross-cache free, and freeing a page via the slab API. Many tests allocate, poison or preserve a value, free memory, then touch it or check whether prior contents were cleared.

## Dependencies
It depends on the slab allocator, vmalloc, page allocator, KFENCE configuration, scheduler timing, and LKDTM expected-config helpers for init-on-free/init-on-alloc interpretation.

## Integration Points
`heap_crashtypes` plugs into LKDTM core. The init/exit hooks are called from `core.c`, so cache setup exists before users trigger heap tests.

## Risks
These tests are destructive by design. Detection can vary by allocator configuration, KASAN, memory tagging, SLUB debug settings, KFENCE sampling interval, and boot parameters such as `init_on_free` or `init_on_alloc`.

## Test/Build Signals
Success is usually a hardening report, warning, crash, or poisoned/initialized-memory log. A `FAIL` line means the expected allocator protection did not trigger for that configuration.
