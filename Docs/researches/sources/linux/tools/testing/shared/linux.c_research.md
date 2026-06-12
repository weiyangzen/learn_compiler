# Research: sources/linux/tools/testing/shared/linux.c

## Purpose
Implements userspace stand-ins for selected Linux kernel allocation APIs used by shared data-structure tests.

## Important APIs/Data Structures
Defines globals `nr_allocated`, `preempt_count`, `test_verbose`, `struct kmem_cache` operations such as `kmem_cache_alloc_lru()`, `kmem_cache_free()`, bulk allocation/free helpers, cache creation, slab sheaf helpers, and `test_kmem_cache_bulk()`.

## Control Flow
Cache creation records object size/alignment and optional callbacks. Allocation paths use malloc-style memory, maintain allocation counters, poison or zero memory as needed, and optionally satisfy requests from slab sheaves. Free paths invoke callbacks, update counters, and return memory or sheaves to userspace allocators.

## Dependencies
Uses libc allocation/string/pthread APIs plus shim headers for `gfp_t`, poison values, kernel lists, and slab-like types.

## Integration Points
Allows kernel data structures such as maple tree, xarray, radix tree, and VMA tests to run in userspace while using familiar `kmem_cache_*` APIs.

## Risks
The shim approximates kernel allocation semantics; concurrency, GFP flags, poisoning, and sheaf behavior may not perfectly match real slab allocators.

## Test/Build Signals
Build and runtime allocator self-checks, especially `test_kmem_cache_bulk()`, show whether the shim supports current test expectations.
