# Research: sources/linux/mm/mempool.c

## Purpose

`mempool.c` implements guaranteed-reserve memory pools for callers that must make progress under severe memory pressure. A mempool combines caller-provided allocation/free callbacks with a preallocated reserve, retry/wait logic, fault-injection hooks, and debug/KASAN poisoning so subsystems can avoid allocation deadlocks in reclaim or I/O paths.

## Important APIs/Data Structures

- Main object is `struct mempool`, with `min_nr`, `curr_nr`, `elements`, `pool_data`, callback pointers, a spinlock, and a waitqueue.
- Lifecycle APIs are `mempool_init_node()`, `mempool_init_noprof()`, `mempool_create_node_noprof()`, `mempool_exit()`, `mempool_destroy()`, and `mempool_resize()`.
- Allocation/free APIs are `mempool_alloc_noprof()`, `mempool_alloc_bulk_noprof()`, `mempool_alloc_preallocated()`, `mempool_free_bulk()`, and `mempool_free()`.
- Common callback pairs are `mempool_alloc_slab()`/`mempool_free_slab()`, `mempool_kmalloc()`/`mempool_kfree()`, and `mempool_alloc_pages()`/`mempool_free_pages()`.
- Debug helpers include `poison_element()`, `check_element()`, `kasan_poison_element()`, `kasan_unpoison_element()`, `add_element()`, and `remove_element()`.
- Fault-injection state is `fail_mempool_alloc` and `fail_mempool_alloc_bulk`, initialized by `mempool_faul_inject_init()`.

## Control Flow

Initialization sets the lock, callbacks, pool data, waitqueue, and element array. `mempool_init_node()` then preallocates at least `max(1, min_nr)` elements through the caller's `alloc` callback, adding each reserve element through `add_element()` so debug poisoning and KASAN state are applied. `mempool_create_node_noprof()` allocates the `struct mempool` and delegates to the embedded initializer.

`mempool_alloc_noprof()` first adjusts GFP flags with `mempool_adjust_gfp()` to avoid global emergency reserves, page-allocator retry loops, and warnings. It tries the backing `alloc` callback with a non-reclaim first pass. If the callback fails or fault injection forces reserve usage, it attempts to remove an element from the reserve with `mempool_alloc_from_pool()`. If reserve allocation cannot proceed and direct reclaim is allowed, it retries with the full adjusted mask and may sleep on the pool waitqueue.

Bulk allocation follows the same pattern but fills an array. `mempool_alloc_bulk_noprof()` first tries per-element callback allocation, then uses `mempool_alloc_from_pool()` to satisfy missing entries from the reserve, and repeats until all requested slots are populated.

Freeing uses `mempool_free_bulk()`. It uses memory barriers paired with allocation to make `curr_nr` observations safe in handoff patterns, refills the reserve while `curr_nr < min_nr`, handles the `min_nr == 0` edge case by keeping one element available for waiters, wakes sleepers if reserve state changed, and returns how many caller slots were consumed. `mempool_free()` frees to the backing callback only if the reserve did not need the element.

`mempool_resize()` shrinks by freeing surplus reserve elements outside the lock, or grows by allocating a larger element pointer array and lazily filling missing reserve elements. It tolerates concurrent allocation/free activity but requires callers to avoid concurrent destroy.

## Dependencies

- Core allocation and object APIs: `kmalloc`, `kfree`, `kmalloc_array_node`, `kmem_cache_alloc_noprof`, `kmem_cache_free`, `alloc_pages_noprof`, and `__free_pages`.
- Synchronization: spinlocks with IRQ save/restore, waitqueues, `io_schedule_timeout()`, and explicit `smp_wmb()/smp_rmb()` pairing.
- Debug/instrumentation: KASAN mempool poisoning, SLUB debug poisoning, kmemleak trace updates, fault injection debugfs attributes, and `might_alloc()/might_sleep()`.
- Optional behavior depends on `CONFIG_SLUB_DEBUG_ON` and `CONFIG_HIGHMEM`.

## Integration Points

- The file exports the generic mempool API used by block, filesystem, device, and library code that need bounded allocation failure behavior.
- Common pool helper callbacks let callers build slab-backed, kmalloc-backed, or page-backed pools without custom callback implementations.
- Fault-injection debugfs files `fail_mempool_alloc` and `fail_mempool_alloc_bulk` allow tests to force reserve paths.
- KASAN and SLUB debug hooks integrate reserved elements with memory-error detection, poisoning free elements and unpoisoning/checking them on allocation.

## Risks

- Mempools are only safe if callers size `min_nr` correctly and do not hold resources while waiting in a way that prevents elements from being returned.
- Callback semantics matter: allocation/free callbacks may sleep, and allocation from IRQ context must use compatible GFP flags and callback behavior.
- `__GFP_ZERO` is explicitly warned against for `mempool_alloc_noprof()`; callers expecting zeroed memory must clear it themselves after allocation.
- The barrier pairing in allocation/free is subtle and protects rare cross-task handoff patterns; simplifying it risks missed wakeups or reserve underfill.
- Local source anomaly: `mempool_init_node()` visibly contains a duplicated nested `if (unlikely(!element)) {`, which would make brace structure suspect and should be compile-checked.

## Test/Build Signals

- Build signal: `mempool.o` is part of core `mm/Makefile` `obj-y`, so it is always compiled in this tree configuration.
- Fault-injection paths are registered at `late_initcall()` and can force both single and bulk allocation reserve usage.
- Useful test cases include initialization failure unwinding, zero-minimum pools, resizing up/down under concurrent allocation/free, bulk allocation with partial prefilled arrays, non-sleeping allocation failure, sleeping wait/wakeup behavior, and SLUB/KASAN poisoning.
- The local duplicated `if` in initialization is a direct build signal to run a C compile or syntax check before relying on runtime tests.
