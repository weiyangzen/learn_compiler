# Research: sources/linux/lib/tests/slub_kunit.c

## Purpose
This file tests SLUB allocator diagnostics and edge behavior, including redzone corruption detection, poison/freepointer validation, RCU freeing with cache destruction, leak detection, krealloc redzone zeroing, and optional no-lock allocation from perf overflow context.

## Important APIs/Data Structures
- `slab_errors` is exported to the test through a KUnit named resource so SLUB validation can count detected errors.
- `test_kmem_cache_create()` wraps `kmem_cache_create()` and marks caches to skip KFENCE.
- `struct test_kfree_rcu_struct`, `struct cache_destroy_work`, and `struct test_nolock_context` support RCU and perf-event cases.
- Tests use `validate_slab_cache()`, `kmem_cache_alloc/free/destroy`, `__kmalloc_cache_noprof`, `krealloc`, `kfree_rcu`, workqueues, and optionally `kmalloc_nolock`/`kfree_nolock`.

## Control Flow
Each case creates a dedicated cache, performs a controlled corruption or lifecycle scenario, calls validation where relevant, and compares `slab_errors` to the expected count. KASAN is disabled around deliberate out-of-bounds writes so SLUB validation observes them. RCU tests skip when the test is built in because the module/cache lifetime scenario requires modular behavior. The perf case creates a hardware counter and allocates/frees repeatedly while the overflow handler exercises no-lock paths.

## Dependencies
The file depends on KUnit, KUnit bug support, SLUB internals through `../mm/slab.h`, RCU, delay/workqueue support, random delay bytes, KASAN control helpers, and optional `CONFIG_PERF_EVENTS`.

## Integration Points
The suite is named `slub_test`. It integrates tightly with SLUB debug internals and allocator hardening behavior rather than only public slab APIs.

## Risks
Many tests intentionally corrupt memory and rely on precise diagnostic error counts. KASAN, KFENCE, build-in vs module mode, and perf availability change which cases run. Direct inclusion of SLUB internals makes the suite sensitive to allocator implementation changes.

## Test/Build Signals
`test_init()` resets and registers `slab_errors` before each case. Passing signals are exact error-count matches for corruption/leak tests, zero errors for valid RCU/krealloc/no-lock paths, and KUnit skips for unsupported configurations.
