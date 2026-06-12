# Research: sources/linux/mm/slub.c

## Purpose

`sources/linux/mm/slub.c` implements the Linux SLUB allocator backend for slab and kmalloc-family allocations. It manages object caches (`struct kmem_cache`), slab pages (`struct slab`), per-node partial slab lists, per-CPU object batching through "sheaves", NUMA-node shared "barns" for exchanging sheaves, large kmalloc pass-through allocations, debug validation, memory-accounting hooks, and allocator observability through `/proc/slabinfo`, sysfs, debugfs, tracepoints, and optional statistics.

The file is the allocator execution engine behind public APIs such as `kmem_cache_alloc*()`, `kmem_cache_free()`, `kmalloc*()`, `kfree()`, `ksize()`, `krealloc*()`, `kvmalloc*()`, `kvfree*()`, and bulk allocation/free variants. It also provides cache lifecycle operations used by the common slab layer: `do_kmem_cache_create()`, `__kmem_cache_shutdown()`, `__kmem_cache_release()`, `__kmem_cache_empty()`, and `__kmem_cache_shrink()`.

## Important APIs and Data Structures

The major exported or externally consumed APIs are:

- `kmem_cache_alloc_noprof()`, `kmem_cache_alloc_lru_noprof()`, and `kmem_cache_alloc_node_noprof()` allocate one object from a specific cache, optionally with LRU or NUMA-node policy.
- `kmem_cache_free()` and `kmem_cache_free_bulk()` free one or many objects back to their owning cache.
- `kmem_cache_alloc_bulk_noprof()` allocates arrays of cache objects.
- `kmem_cache_charge()` applies deferred memcg charging to an already allocated object.
- `kmem_cache_prefill_sheaf()`, `kmem_cache_alloc_from_sheaf_noprof()`, `kmem_cache_refill_sheaf()`, `kmem_cache_return_sheaf()`, and `kmem_cache_sheaf_size()` expose explicit sheaf batching support.
- `__kmalloc_noprof()`, `__kmalloc_node_noprof()`, `__kmalloc_cache_noprof()`, `__kmalloc_cache_node_noprof()`, `__kmalloc_large_noprof()`, `__kmalloc_large_node_noprof()`, and `kmalloc_nolock_noprof()` implement normal, node-aware, cache-specific, large-page, and NMI/lock-constrained kmalloc paths.
- `kfree()`, `kfree_nolock()`, `kvfree_rcu_cb()`, `kvfree()`, `kvfree_atomic()`, `kvfree_sensitive()`, `krealloc_node_align_noprof()`, `__kvmalloc_node_noprof()`, and `kvrealloc_node_align_noprof()` implement freeing and resizing for kmalloc/vmalloc-compatible allocations.
- `do_kmem_cache_create()`, `__kmem_cache_shutdown()`, `__kmem_cache_release()`, `__kmem_cache_empty()`, and `__kmem_cache_shrink()` handle cache creation, teardown, emptiness checks, and reclaim.
- `kmem_cache_init()` and `kmem_cache_init_late()` bootstrap SLUB, kmalloc caches, CPU hotplug callbacks, freelist randomization, and the per-CPU flush workqueue.
- `kmem_cache_flags()`, slab order parameters, `slab_strict_numa`, sysfs attributes, debugfs trace files, and `get_slabinfo()` provide configuration and reporting surfaces.

Core local structures include:

- `struct slab_sheaf`: a variable-length object pointer array used as a per-CPU allocation/free batch, an RCU delayed-free batch, or a node-barn list element.
- `struct slub_percpu_sheaves`: per-CPU state containing a `local_trylock_t`, a non-null `main` sheaf, an optional `spare` sheaf, and an optional `rcu_free` sheaf.
- `struct node_barn`: per-NUMA-node shared lists of full and empty sheaves guarded by `barn->lock`.
- `struct kmem_cache_node`: per-cache/per-node partial slab list, partial count, and, under debug, full slab list plus slab/object counters.
- `struct partial_context` and `struct partial_bulk_context`: small state objects for partial-list allocation and bulk refill searches.
- `struct track`: allocation/free caller metadata used by `SLAB_STORE_USER`, debugfs tracing, and object diagnostic printing.
- `struct detached_freelist`: temporary same-slab freelist built during bulk free so one synchronization operation can release multiple objects.
- `enum slab_flags`, `enum stat_item`, and debug flag macros define slab page flag usage and optional SLUB statistics counters.

The most important object-layout fields are maintained in `struct kmem_cache`: `object_size`, `size`, `inuse`, `offset`, `align`, `red_left_pad`, `oo`, `min`, `min_partial`, `sheaf_capacity`, `cpu_sheaves`, `per_node`, and optional hardening/debug/accounting fields. `calculate_sizes()` derives free-pointer placement, debug metadata, KASAN metadata, slab object extension placement, object stride, and allocation order.

## Control Flow

Single-object allocation enters `slab_alloc_node()`. The function runs `slab_pre_alloc_hook()` for allocation sanity and failslab injection, tries `kfence_alloc()`, then tries `alloc_from_pcs()` to pop from the current CPU's main sheaf. If no sheaf object is available, it falls back through `__slab_alloc_node()` into `___slab_alloc()`, which searches local and optionally remote partial slab lists (`get_from_partial()` and `get_from_any_partial()`), allocates a new slab with `new_slab()`/`allocate_slab()`, and either allocates one object for debug/TINY caches or initializes a regular slab and returns an object from its freelist. Successful allocations then pass through `slab_post_alloc_hook()` for KASAN tagging, zeroing, kmemleak, KMSAN, allocation profiling, and memcg charging.

Bulk allocation first tries `alloc_from_pcs_bulk()` for already cached sheaf objects. If this cannot satisfy the request, `__kmem_cache_alloc_bulk()` calls `refill_objects()`, which steals freelists from partial slabs in bulk with `get_partial_node_bulk()` and `get_freelist_nofreeze()`, optionally searches remote NUMA partials, and finally allocates new slabs with `alloc_from_new_slab()`. KFENCE is handled specially by inserting at most one KFENCE object into the returned array.

Freeing enters `kmem_cache_free()` or `kfree()`. Single-cache frees run `slab_free()`: memcg and allocation-tag hooks are applied, `slab_free_hook()` performs KASAN/KMSAN/init/RCU debug processing, and local non-pfmemalloc objects are pushed into the per-CPU sheaf via `free_to_pcs()`. If the sheaf path is unavailable or inappropriate, `__slab_free()` updates the slab freelist and counters with `slab_update_freelist()`, using `cmpxchg_double` when available or `slab_lock()` otherwise. It only takes the per-node `list_lock` when a slab moves between full, partial, and empty states. Empty slabs beyond `min_partial` are discarded with `discard_slab()`.

Bulk free uses `build_detached_freelist()` to group same-slab objects into an in-object freelist, then releases each group through `slab_free_bulk()` or `__kmem_cache_free_bulk()`. For sheaf-capable caches, `kmem_cache_free_bulk()` uses `free_to_pcs_bulk()`, which batches local objects into per-CPU sheaves and sends remote, pfmemalloc, or overflow objects to the slab slow path.

Sheaf replacement is handled by `__pcs_replace_empty_main()` on allocation and `__pcs_replace_full_main()` on free. These functions use the current CPU's spare sheaf first, then exchange full/empty sheaves with the NUMA-node barn, then allocate/refill/flush sheaves only on slower paths. `__kfree_rcu_sheaf()` batches RCU frees in a per-CPU `rcu_free` sheaf and flushes full sheaves through `call_rcu()` to `rcu_free_sheaf()`. `flush_all()`, `flush_all_cpus_locked()`, `flush_rcu_sheaves_on_cache()`, CPU hotplug callbacks, cache shrink, and cache shutdown force sheaves back to slab pages.

Cache creation flows through `do_kmem_cache_create()`: apply debug flags via `kmem_cache_flags()`, initialize random hardening state, store constructor/usercopy parameters, call `calculate_sizes()`, enable cmpxchg-double fast mode when supported, compute `min_partial`, allocate per-CPU sheaves, initialize per-node nodes and barns, initialize stats, and attach sysfs/debugfs entries after boot. Bootstrapping in `kmem_cache_init()` creates `kmem_cache_node`, `kmem_cache`, and kmalloc caches before enabling normal sheaves and CPU hotplug integration.

## Dependencies

This file depends heavily on Linux MM, slab, and instrumentation infrastructure:

- Slab common definitions from `linux/slab.h`, local `"slab.h"`, and `"internal.h"` provide `struct kmem_cache`, kmalloc bucket lookup, cache flags, slab state, and common lifecycle helpers.
- Page allocator interfaces allocate/free frozen pages, handle large kmalloc pages, set slab page flags, charge vmstat counters, and account reclaimed pages.
- Concurrency primitives include `local_trylock_t`, spinlocks, bit spinlocks, mutexes, CPU hotplug locks, irq work, workqueues, RCU callbacks/barriers, atomic counters, cmpxchg-double helpers, and lockdep wait overrides.
- NUMA and policy code supplies node selection, zonelists, mempolicy slab node selection, cpuset filtering, memoryless-node handling, and memory hotplug notifiers.
- Debug and hardening integrations include KASAN, KMSAN, KFENCE, freelist randomization, freelist pointer hardening, hardened usercopy, failslab, debugobjects, stackdepot, KUnit hooks, and optional `CONFIG_SLUB_DEBUG` validation.
- Accounting integrations include memcg slab object extensions, allocation profiling codetags, kmemleak, vmstat, and `list_lru` charging hooks.
- Observability depends on tracepoints (`trace/events/kmem.h`), printk diagnostics, sysfs/kobject support, debugfs/seq_file, `/proc/slabinfo` data structures, and optional `CONFIG_SLUB_STATS`.

## Integration Points

The file is the concrete allocator used by generic slab and kmalloc interfaces. Callers normally arrive through public wrappers/macros in headers and common slab code, while this file performs the backend work and exports the core symbols used by other kernel subsystems.

Allocation and free instrumentation is integrated at several precise points: tracepoints wrap public allocate/free calls, KASAN/KMSAN hooks wrap object publication and retirement, KFENCE can replace normal allocation/free, kmemleak sees allocated objects after KASAN tagging, memcg hooks charge or uncharge objects, and allocation profiling updates per-object `slabobj_ext` state.

Cache lifecycle is integrated with boot and hotplug. `kmem_cache_init()` creates bootstrap caches and registers memory and CPU hotplug callbacks. `slab_memory_callback()` provisions or shrinks per-node state as memory nodes appear or disappear. `slub_cpu_dead()` flushes per-CPU sheaves for offline CPUs, while `slub_cpu_setup()` creates barns for newly relevant nodes.

Administration and debugging are integrated through kernel parameters (`slab_debug`, `slub_debug`, `slab_min_order`, `slub_min_order`, `slab_max_order`, `slub_max_order`, `slab_min_objects`, `slub_min_objects`, `slab_strict_numa`), sysfs cache attributes under the slab kset, debugfs allocation/free trace files when `SLAB_STORE_USER` is active, and `get_slabinfo()` for `/proc/slabinfo`.

Large allocations integrate with page allocation rather than slab object caches. `___kmalloc_large_node()` allocates compound pages, marks them `PageLargeKmalloc`, applies KASAN/KMSAN/kmemleak handling, and `free_large_kmalloc()` reverses those steps from `kfree()`/bulk-free paths.

## Risks

The highest-risk area is concurrency correctness. The allocator deliberately combines lockless freelist counter updates, per-CPU local locks, node list locks, barn locks, RCU callbacks, irq-disabled regions, and trylock-only no-lock paths. Reordering or widening these regions can create freelist corruption, list corruption, missed RCU frees, invalid lock nesting on PREEMPT_RT, or hard-to-reproduce allocation failures.

The sheaf/barn layer has several race-recovery paths for migration, interrupt interleavings, depleted barns, full barns, and bootstrap/debug caches with disabled sheaves. Changes must preserve assumptions that `pcs->main` is always valid when unlocked, that sheaf capacity matches the cache, that pfmemalloc and remote-node objects are not cached locally in normal cases, and that flush operations cannot miss an in-flight RCU sheaf.

Debug metadata layout is delicate. `calculate_sizes()`, `get_info_end()`, `freeptr_outside_object()`, red zones, `struct track`, original kmalloc size storage, KASAN metadata, and `slabobj_ext` placement must agree. A small layout mistake can break redzone checking, KASAN/KMSAN metadata, hardened usercopy bounds, object extension indexing, or cache merging safety.

The no-lock paths (`kmalloc_nolock_noprof()`, `kfree_nolock()`) are constrained by architecture support, context, and GFP bits. Accidentally introducing sleeping locks, page allocator paths that spin, or unsupported hooks into these paths would break NMI/hardirq safety.

Memcg and allocation profiling depend on object extension allocation while avoiding recursion and self-pinning slabs. `obj_exts_alloc_size()`, `__GFP_NO_OBJ_EXT`, `SLAB_NO_OBJ_EXT`, and `SLAB_NOLEAKTRACE` are important safeguards. Incorrect extension allocation can make slabs unfreeable or produce inaccurate accounting.

Cache shutdown and shrink rely on flushing all CPU and RCU sheaves before evaluating partial lists and object counters. Missed sheaf contents can make a cache appear non-empty, leak objects, or allow use-after-free against cache metadata.

## Test and Build Signals

Useful build signals come from compiling with combinations of `CONFIG_SLUB_DEBUG`, `CONFIG_SLUB_STATS`, `CONFIG_SLAB_FREELIST_RANDOM`, `CONFIG_SLAB_FREELIST_HARDENED`, `CONFIG_SLAB_OBJ_EXT`, `CONFIG_MEMCG`, `CONFIG_MEM_ALLOC_PROFILING`, `CONFIG_KASAN`, `CONFIG_KMSAN`, `CONFIG_KFENCE`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_NUMA`, `CONFIG_PREEMPT_RT`, and `CONFIG_SLUB_TINY`. This file is highly conditional, so compile coverage across these options matters.

Runtime debug signals include booting with `slab_debug`/`slub_debug` options, reading and writing `/sys/kernel/slab/<cache>/validate`, `shrink`, `failslab`, `remote_node_defrag_ratio`, and the `CONFIG_SLUB_STATS` counters, checking `/proc/slabinfo`, and inspecting debugfs `alloc_traces`/`free_traces` for caches with user tracking.

KUnit integration is visible through `slab_add_kunit_errors()` and `slab_in_kunit_test()`, which suppress some normal WARN/reporting behavior and count expected slab errors. Existing slab/KASAN/KFENCE/memcg/usercopy/failslab tests are the most relevant regression suites.

Functional stress signals should cover single and bulk allocation/free, kmalloc large allocation fallback, `kfree()` of large and slab objects, explicit sheaf prefill/refill/return, RCU frees through `kvfree_rcu_cb()`/`__kfree_rcu_sheaf()`, CPU hotplug flushing, memory-node hotplug callbacks, cache shrink/shutdown, strict NUMA behavior, pfmemalloc handling, and no-lock allocation/free in permitted contexts.

Diagnostic warnings to treat as allocator failures include `SLUB: Unable to allocate memory`, slab consistency reports, redzone/poison/padding overwrite reports, "Freepointer corrupt", "Freelist cycle detected", wrong object counts, bad-cache free warnings, hardened usercopy aborts, KASAN/KMSAN reports, lockdep reports, and RCU/barrier-related shutdown hangs.
