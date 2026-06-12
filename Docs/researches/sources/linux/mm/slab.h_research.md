# Research: sources/linux/mm/slab.h

## Purpose

`slab.h` contains internal slab and SLUB allocator definitions shared by allocator implementation files. It defines the in-memory layout for `struct slab`, cache metadata in `struct kmem_cache`, freelist ABA protection types, helper conversions between pages, folios, slabs, and objects, kmalloc cache lookup helpers, allocator state, debug hooks, memcg object extension hooks, initialization policy helpers, and declarations for allocator-provided functions.

## Important APIs and Data Structures

`struct freelist_counters` combines a freelist pointer with packed counters, including in-use object count, object count, frozen/corruption bit, and optional stride. On supported architectures it can be updated as `freelist_full_t` with a double-word compare-exchange to reduce ABA hazards.

`struct slab` overlays selected `struct page` fields and represents the first page of a slab folio. Static assertions ensure field offsets match `struct page`, that `struct slab` fits in `struct page`, and that the freelist fields are aligned when ABA-safe atomics are available.

`struct kmem_cache` describes an allocation cache: object size and alignment, flags, order/object packing, constructor, redzone and metadata offsets, name, global list linkage, optional sysfs kobject, randomization state, NUMA settings, KASAN/usercopy/debug stats, per-cpu sheaves, and per-node pointers.

Important helpers include `slab_folio()`, `page_slab()`, `slab_page()`, `slab_address()`, `slab_nid()`, `slab_pgdat()`, `virt_to_slab()`, `slab_order()`, `slab_size()`, `cache_has_sheaves()`, `nearest_obj()`, `obj_to_index()`, `objs_per_slab()`, `kmalloc_slab()`, `is_kmalloc_cache()`, `is_kmalloc_normal()`, `kmem_cache_debug_flags()`, `metadata_access_enable()`, `metadata_access_disable()`, `slab_obj_exts()`, `slab_obj_ext()`, `cache_vmstat_idx()`, `large_kmalloc_order()`, `large_kmalloc_size()`, `slab_want_init_on_alloc()`, `slab_want_init_on_free()`, and `slub_debug_orig_size()`.

## Control Flow

This is a header, so control flow is mainly inline helper flow. `page_slab()` takes a page, finds its compound head, checks the encoded page type for `PGTY_slab`, and returns a slab pointer or NULL. Object-index helpers compute an object's index in a slab using reciprocal division and KASAN tag reset. `kmalloc_slab()` selects the proper kmalloc cache bucket from either a supplied bucket set or the global kmalloc caches, using `kmalloc_size_index` for small sizes and `fls(size - 1)` for larger sizes.

Initialization-state users compare against `enum slab_state` values `DOWN`, `PARTIAL`, `UP`, and `FULL`. Debug helpers are compiled into no-ops when disabled, while `kmem_cache_debug_flags()` checks the SLUB debug static key before consulting cache flags. Object extension helpers mask memcg flags from `slab->obj_exts`, enable sanitizer metadata access while object extension metadata is inspected, and compute per-object extension addresses by stride.

Allocation clearing policy is determined by `slab_want_init_on_alloc()` and `slab_want_init_on_free()`, combining static keys for init-on-alloc/free with cache constructors, RCU-safe caches, poison flags, and `__GFP_ZERO`.

## Dependencies

The header depends on reciprocal division, list LRU, local locks, randomization, kobjects, scheduler mm state, memcontrol, KFENCE, KASAN, KMSAN hooks used through included headers, kmalloc cache declarations, memcg object extension flags, and numerous compile-time configuration options such as `CONFIG_64BIT`, `CONFIG_MEMCG`, `CONFIG_SYSFS`, `CONFIG_SLAB_FREELIST_HARDENED`, `CONFIG_SLAB_FREELIST_RANDOM`, `CONFIG_KASAN_GENERIC`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_SLUB_STATS`, `CONFIG_SLUB_DEBUG`, `CONFIG_SLAB_OBJ_EXT`, and `CONFIG_PRINTK`.

## Integration Points

Allocator implementation files include this header to create and destroy caches, locate slabs from objects, compute object indexes, update vmstat slab counters, expose sysfs/debugfs slab state, handle KASAN/KFENCE/usercopy checks, perform memcg slab accounting, create randomized freelist sequences, and inspect heap objects for diagnostics. Public slab APIs are declared elsewhere, but this file is the internal contract between generic mm code and SLUB/slab implementation details.

## Risks

The largest risk is layout coupling. `struct slab` deliberately aliases `struct page`; any field movement must preserve the static assertions and all architecture alignment requirements. Freelist ABA handling depends on architecture-provided compare-exchange width and aligned `struct page`. Object extension helpers require callers to use the get/put metadata access section and not dereference masked `obj_exts` values directly. Debug and sanitizer conditionals create many build variants where a helper can be a no-op in one configuration and active in another. `kmalloc_slab()` assumes size validation by its caller.

## Test and Build Signals

Build coverage should include 32-bit and 64-bit configurations, architectures with and without wide freelist compare-exchange, `CONFIG_MEMCG`, `CONFIG_SLAB_OBJ_EXT`, `CONFIG_SLUB_DEBUG`, KASAN/KFENCE, hardened usercopy, freelist randomization and hardening, sysfs, and tiny SLUB. Runtime signals include slab allocation/free stress, kmalloc size-class correctness, memcg slab accounting, init-on-alloc/free behavior, KASAN/KMSAN silence for intentional metadata access, sysfs/debugfs slab lifecycle, and no VM warnings from layout or object extension checks.
