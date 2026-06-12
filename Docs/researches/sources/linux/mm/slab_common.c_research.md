# Research: sources/linux/mm/slab_common.c

## Purpose

`sources/linux/mm/slab_common.c` implements slab allocator behavior shared across the concrete Linux slab backends. It owns global slab-cache state, cache creation and aliasing policy, kmalloc cache bootstrap, cache teardown, slab information reporting, sensitive free helpers, and the generic `kvfree_rcu()` batching implementation when `CONFIG_KVFREE_RCU_BATCHED` is enabled. The file is intentionally allocator-strategy independent: backend-specific work is delegated through hooks such as `do_kmem_cache_create()`, `__kmem_cache_shutdown()`, `__kmem_cache_shrink()`, `get_slabinfo()`, and `__kmem_obj_info()`.

## Important APIs and Data Structures

- Global allocator state:
  - `enum slab_state slab_state` tracks initialization progress and gates APIs like `slab_is_available()`.
  - `LIST_HEAD(slab_caches)` stores all active `struct kmem_cache` objects.
  - `DEFINE_MUTEX(slab_mutex)` serializes cache-list creation, aliasing, shrink/info traversal, and destruction.
  - `struct kmem_cache *kmem_cache` is the cache used to allocate `struct kmem_cache` descriptors.
- Cache creation APIs:
  - `__kmem_cache_create_args()` validates caller arguments, applies debug/usercopy policy, tries merge aliasing, creates the cache, and exports the result.
  - `kmem_buckets_create()` creates per-size cache buckets for dynamic allocation users when `CONFIG_SLAB_BUCKETS` is available.
  - `create_boot_cache()`, `create_kmalloc_cache()`, and `create_kmalloc_caches()` build boot-time slab and kmalloc caches.
- Cache lifecycle APIs:
  - `kmem_cache_destroy()` handles refcounts, outstanding RCU frees, KASAN shutdown, backend shutdown, sysfs/debugfs unlinking, and final descriptor release.
  - `kmem_cache_shrink()` forwards reclaim to the backend after KASAN preparation.
  - `kmem_cache_size()` returns a cache's public object size.
- Kmalloc metadata:
  - `kmalloc_caches[NR_KMALLOC_TYPES]` stores the normal, reclaim, cgroup, DMA, and optional randomized kmalloc cache arrays.
  - `kmalloc_size_index[24]` maps small allocation sizes to kmalloc cache indices.
  - `kmalloc_info[]` gives boot-time names and sizes for kmalloc caches through `INIT_KMALLOC_INFO()`.
  - `kmalloc_size_roundup()` reports the actual allocation bucket size for a requested size.
- Diagnostics and helpers:
  - `kmem_dump_obj()` prints slab provenance for a pointer when `CONFIG_PRINTK` is enabled.
  - `/proc/slabinfo` support is provided under `CONFIG_SLUB_DEBUG` through `seq_operations` and `proc_ops`.
  - `dump_unreclaimable_slab()` prints unreclaimable slab usage for OOM diagnostics.
  - `kfree_sensitive()` zeroes the full allocated buffer before `kfree()`.
  - `bpf_get_kmem_cache()` is a BPF kfunc that maps an address to its owning `kmem_cache`.
- Batched RCU-free structures:
  - `struct kvfree_rcu_bulk_data` is a page-sized record array plus an RCU grace-period snapshot.
  - `struct kfree_rcu_cpu_work` represents a detached batch handled by `queue_rcu_work()`.
  - `struct kfree_rcu_cpu` is the per-CPU queue/cache state for pending `kvfree_rcu()` work, delayed monitor work, page-cache refill work, and fallback linked-list frees.

## Control Flow

Cache creation starts in `__kmem_cache_create_args()`. It enables SLUB debug support when requested, forces unmergeable behavior for sheaf-specific caches, locks `slab_mutex`, runs sanity and flag checks, normalizes hardened-usercopy fields, and calls `__kmem_cache_alias()`. Aliasing uses `find_mergeable()`, which computes final alignment and searches `slab_caches` in reverse for a compatible cache with compatible merge flags, no constructors, no usercopy region, no no-merge flags, compatible alignment, and little size waste. If an alias is found, sysfs is updated, the cache refcount rises, and `object_size`/`inuse` are widened to satisfy zeroing semantics. Otherwise the code duplicates the cache name, computes alignment, calls `create_cache()`, and delegates physical backend initialization to `do_kmem_cache_create()`.

Cache destruction starts in `kmem_cache_destroy()`. It ignores null or invalid KASAN cache pointers, drains cache-specific `kvfree_rcu()` work, optionally waits for SLUB RCU debug callbacks, waits for deferred nolock frees, then locks CPU hotplug and `slab_mutex`. Refcounted aliases just decrement and return. A final cache runs KASAN shutdown, backend shutdown, warning logic for live objects, list removal, sysfs/debugfs unlink, optional RCU barrier for `SLAB_TYPESAFE_BY_RCU`, and `kmem_cache_release()`, which chooses sysfs-backed or direct backend release.

Kmalloc bootstrap flows through `setup_kmalloc_cache_index_table()` and `create_kmalloc_caches()`. The index table is patched for large `KMALLOC_MIN_SIZE` alignments. `create_kmalloc_caches()` iterates all kmalloc cache types, creates special 96/192 byte caches when alignment allows, then creates power-of-two caches. `new_kmalloc_cache()` applies type-specific flags, handles memcg-disabled sharing, optional randomized no-merge caches, and minimum DMA/cache alignment redirection to a larger aligned cache index. After all arrays exist, `slab_state` becomes `UP` and the optional `kmem_buckets_cache` is created.

The `CONFIG_KVFREE_RCU_BATCHED` path queues `kvfree_call_rcu()` requests on per-CPU `kfree_rcu_cpu` state. The preferred path records pointers in page-sized `kvfree_rcu_bulk_data` arrays, split between slab/kfree and vmalloc/vfree channels. If bulk storage is unavailable and the caller supplied an embedded `rcu_head`, the code queues a linked-list fallback. If the headless one-argument path cannot bulk-record, it drops to synchronous `synchronize_rcu()` plus `kvfree()`. Delayed monitor work periodically drains ready batches or queues `rcu_work`; shrinker callbacks can force draining and back off page-cache refill under memory pressure. `kvfree_rcu_barrier()` and `kvfree_rcu_barrier_on_cache()` flush sheaves and all queued per-CPU batches.

## Dependencies

This file depends heavily on Linux memory-management, RCU, tracing, debug, and allocator headers. Key included interfaces include `linux/slab.h`, `linux/mm.h`, `linux/kfence.h`, `linux/kasan.h`, `linux/memcontrol.h`, `linux/stackdepot.h`, `linux/proc_fs.h`, `linux/debugfs.h`, `linux/dma-mapping.h`, `linux/swiotlb.h`, `trace/events/kmem.h`, `trace/events/rcu.h`, `../kernel/rcu/rcu.h`, `internal.h`, and `slab.h`.

The file intentionally calls backend/internal slab hooks without defining them: `kmem_cache_flags()`, `do_kmem_cache_create()`, `__kmem_cache_release()`, `__kmem_cache_shutdown()`, `__kmem_cache_shrink()`, `get_slabinfo()`, `sysfs_slab_alias()`, `sysfs_slab_release()`, `sysfs_slab_unlink()`, `debugfs_slab_release()`, `defer_free_barrier()`, `__kfree_rcu_sheaf()`, sheaf flushing helpers, and KASAN/KFENCE helpers. It also depends on many configuration macros, especially `CONFIG_SLUB_DEBUG`, `CONFIG_DEBUG_VM`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_MEMCG`, `CONFIG_ZONE_DMA`, `CONFIG_RANDOM_KMALLOC_CACHES`, `CONFIG_SLAB_BUCKETS`, `CONFIG_SLAB_FREELIST_RANDOM`, `CONFIG_BPF_SYSCALL`, and `CONFIG_KVFREE_RCU_BATCHED`.

## Integration Points

- Kernel boot command line: `slub_nomerge`, `slub_merge`, `slab_nomerge`, and `slab_merge` control cache merge policy.
- Public allocator API: exported symbols include `kmem_cache_size`, `__kmem_cache_create_args`, `kmem_buckets_create`, `kmem_cache_destroy`, `kmem_cache_shrink`, `kmalloc_caches`, `kmalloc_size_roundup`, `kfree_sensitive`, and `kvfree_call_rcu`.
- Debug and observability: the file defines kmem tracepoints, optional `/proc/slabinfo`, slab OOM reporting, object provenance dumping, sysfs aliases/releases, debugfs release hooks, and BPF access to a pointer's slab cache.
- Memory safety subsystems: cache lifecycle integrates with KASAN quarantine/shrink/unpoisoning, KFENCE cache shutdown and object info, hardened usercopy metadata, kmemleak ignoring for deferred frees, and optional freelist randomization.
- RCU integration: `kvfree_call_rcu()`, `kvfree_rcu_barrier()`, `kvfree_rcu_barrier_on_cache()`, `kfree_rcu_scheduler_running()`, and `kvfree_rcu_init()` coordinate deferred freeing, scheduler start, shrinker pressure, workqueues, and RCU grace-period snapshots.
- Memcg, DMA, and architecture integration: kmalloc cache creation adjusts flags and cache selection for cgroup accounting, DMA zones, unaligned SWIOTLB bounce constraints, `arch_slab_minalign()`, and `ARCH_KMALLOC_MINALIGN`.

## Risks

- Cache merging is correctness-sensitive. Missing a metadata-affecting flag in `SLAB_NEVER_MERGE` or `SLAB_MERGE_SAME` can merge caches with incompatible object layouts, usercopy regions, constructors, or accounting semantics.
- `__kmem_cache_alias()` mutates `object_size` and `inuse` on an existing cache to preserve zeroing semantics. Any backend or debug metadata that assumes these fields remain fixed after creation can break.
- `create_cache()` validates `freeptr_offset` only for specific cases. Incorrect constructor, `SLAB_TYPESAFE_BY_RCU`, or alignment combinations can corrupt freelist handling.
- Cache destruction must wait for several deferred paths: `kvfree_rcu()`, SLUB RCU debug callbacks, `kfree_nolock()` deferred work, KASAN quarantine, and `SLAB_TYPESAFE_BY_RCU` slab grace periods. Omitting one barrier risks use-after-free of cache metadata or objects.
- The batched `kvfree_rcu()` implementation mixes per-CPU raw spinlocks, local IRQ state, workqueues, RCU snapshots, shrinkers, and page caching. Race bugs can leak memory, free before grace period completion, or deadlock under reclaim.
- The headless `kvfree_rcu()` path requires sleepable context and has a synchronous fallback. Callers that violate context assumptions can trigger scheduling or latency problems.
- Boot-time kmalloc cache alignment redirection means multiple indices can alias one cache. Changes to `KMALLOC_MIN_SIZE`, `ARCH_KMALLOC_MINALIGN`, or `__kmalloc_index()` must preserve the small-size index invariants and the compile-time limits.
- `/proc/slabinfo` traversal requires `slab_mutex`; OOM reporting uses `mutex_trylock()` to avoid sleeping in risky paths, which means diagnostics can be unavailable under contention.

## Test and Build Signals

- Build coverage should include configurations with and without `CONFIG_SLUB_DEBUG`, `CONFIG_DEBUG_VM`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_MEMCG`, `CONFIG_ZONE_DMA`, `CONFIG_RANDOM_KMALLOC_CACHES`, `CONFIG_SLAB_BUCKETS`, `CONFIG_SLAB_FREELIST_RANDOM`, `CONFIG_BPF_SYSCALL`, and `CONFIG_KVFREE_RCU_BATCHED`, because large portions of the file are conditional.
- Boot logs are important signals: cache creation failures can panic with `SLAB_PANIC`, bad flags warn through `kmalloc_fix_flags()`, duplicate or space-containing cache names warn under `CONFIG_DEBUG_VM`, and `kvfree_rcu_init()` reports clamped `rcu_delay_page_cache_fill_msec`.
- Runtime validation should exercise `kmem_cache_create()`/destroy, merged and unmerged cache behavior, `kmem_cache_shrink()`, `kmalloc_size_roundup()`, `kfree_sensitive()`, and `/proc/slabinfo` when enabled.
- RCU-free validation should exercise `kvfree_call_rcu()` with embedded `rcu_head`, the one-argument headless path, slab and vmalloc pointers, `kvfree_rcu_barrier()`, `kvfree_rcu_barrier_on_cache()`, shrinker-triggered drain, and low-memory fallback behavior.
- Memory-debug signals should be checked with KASAN, KFENCE, kmemleak, debug objects for RCU heads, and SLUB debug flags, since this file coordinates allocator metadata with those subsystems.
