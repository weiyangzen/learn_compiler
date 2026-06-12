# Research: sources/linux/mm/vmalloc.c

## Purpose

`vmalloc.c` implements Linux's virtually contiguous kernel mapping allocator. It manages the vmalloc address space, creates and tears down kernel page-table mappings, backs `vmalloc()` allocations with physical pages, supports `vmap()`/`vm_map_ram()` mappings of caller-supplied pages, exposes safe readers and user remapping helpers, and initializes the allocator state after early boot reservations.

The file is not a simple heap. It is a layered virtual-address manager:

- page-table walkers map and unmap ranges in `init_mm`;
- global and per-node red-black/list structures allocate address ranges;
- lazy purge paths batch TLB/KASAN cleanup;
- `vmap_block` queues optimize short-lived `vm_map_ram()` mappings;
- `vm_struct` records connect exported APIs to the internal `vmap_area` address ranges.

## Important APIs and Data Structures

Public/exported address and page helpers:

- `is_vmalloc_addr()` checks whether a pointer lies in `[VMALLOC_START, VMALLOC_END)`.
- `is_vmalloc_or_module_addr()` includes executable module ranges on supported configurations.
- `vmalloc_to_page()` walks kernel page tables and returns the mapped `struct page`, including tail pages for huge vmap mappings.
- `vmalloc_to_pfn()` wraps `vmalloc_to_page()`.

Mapping and unmapping APIs:

- `vmap_page_range()`, `ioremap_page_range()`, `vmap_pages_range()`, and `vmap_pages_range_noflush()` create kernel mappings over raw physical ranges or arrays of `struct page *`.
- `vunmap_range_noflush()` and `vunmap_range()` remove page-table entries and flush as required.
- `vm_area_map_pages()` and `vm_area_unmap_pages()` map/unmap ranges within a `VM_SPARSE` `vm_struct`.

Area allocation and free APIs:

- `get_vm_area()`, `get_vm_area_caller()`, `__get_vm_area_node()`, and `find_vm_area()` reserve virtual space and return `struct vm_struct`.
- `remove_vm_area()` unlinks an area, unmaps it, poisons it for KASAN, and returns its descriptor.
- `free_vm_area()` frees a reserved area descriptor.

Vmalloc/vmap user-facing allocation APIs:

- `__vmalloc_node_range_noprof()` is the core allocation path for virtually contiguous memory.
- `__vmalloc_node_noprof()`, `__vmalloc_noprof()`, `vmalloc_noprof()`, `vzalloc_noprof()`, `vmalloc_user_noprof()`, `vmalloc_node_noprof()`, `vzalloc_node_noprof()`, `vmalloc_huge_node_noprof()`, `vmalloc_32_noprof()`, and `vmalloc_32_user_noprof()` provide policy wrappers.
- `vrealloc_node_align_noprof()` grows/shrinks vmalloc allocations while preserving contents.
- `vfree()`, `vfree_atomic()`, and `vunmap()` release `vmalloc()` and `vmap()` allocations.
- `vmap()` maps caller-supplied pages into a new contiguous kernel virtual range.
- `vmap_pfn()` maps non-RAM PFNs when `CONFIG_VMAP_PFN` is enabled.

`vm_map_ram()` fast path:

- `vm_map_ram()` maps arrays of pages for short-lived use.
- `vm_unmap_ram()` releases those mappings.
- `vm_unmap_aliases()` flushes outstanding lazy vmap aliases.

Diagnostics and integration helpers:

- `vread_iter()` safely reads from vmalloc ranges for consumers such as `/proc/kcore`, zero-filling holes and I/O/sparse areas.
- `remap_vmalloc_range_partial()` and `remap_vmalloc_range()` expose eligible vmalloc pages to user VMAs.
- `pcpu_get_vm_areas()` and `pcpu_free_vm_areas()` allocate congruent vmalloc ranges for the percpu allocator under `CONFIG_SMP`.
- `register_vmap_purge_notifier()` and `unregister_vmap_purge_notifier()` let other subsystems free space before allocation failure becomes final.
- `/proc/vmallocinfo` is registered by `proc_vmalloc_init()` when `CONFIG_PROC_FS` is enabled.
- `vmalloc_dump_obj()` prints vmalloc allocation context when `CONFIG_PRINTK` is enabled.

Core internal data structures:

- `struct vm_struct` is the externally visible allocation descriptor referenced by callers.
- `struct vmap_area` tracks address ranges, tree/list links, flags, associated `vm_struct`, and augmented subtree size.
- `free_vmap_area_root` and `free_vmap_area_list` form the global free-space allocator. The tree is augmented by maximum free block size.
- `struct vmap_node` partitions busy, lazy, and small-size pooled ranges to reduce contention on large systems.
- `struct rb_list` pairs an RB tree with an address-sorted list and lock.
- `struct vmap_pool` caches free `vmap_area` objects by size up to `MAX_VA_SIZE_PAGES`.
- `struct vmap_block_queue` and `struct vmap_block` implement per-CPU/hash-bucket fast allocation for small `vm_map_ram()` requests.
- `struct vfree_deferred` defers `vfree()` work from atomic contexts.

## Control Flow

Page-table mapping starts in range-level functions such as `vmap_range_noflush()` or `vmap_pages_range_noflush()`. They descend through PGD/P4D/PUD/PMD/PTE levels, allocate page-table pages with tracking helpers, and set entries with the requested protections. Huge mappings are attempted through `vmap_try_huge_pmd()`, `vmap_try_huge_pud()`, and `vmap_try_huge_p4d()` when architecture support, alignment, and size permit. Unmapping mirrors this descent and clears entries before cache/TLB flushes.

Virtual address allocation starts with `alloc_vmap_area()`. It validates size/alignment, optionally takes a ready area from a per-node size pool, otherwise allocates a `vmap_area` object, preloads a split helper for no-edge free-block splits, and calls `__alloc_vmap_area()` against the augmented free tree. The allocator finds the lowest suitable free range, clips it according to full/left/right/no-edge fit classification, inserts the allocated range into the corresponding busy node, populates KASAN vmalloc shadow, and returns the range. If address space is exhausted, it purges lazy areas, calls purge notifiers, and retries when possible.

Freeing reverses this in stages. `remove_vm_area()` finds and unlinks a busy `vmap_area`, performs debug/KASAN cleanup, unmaps the page-table range, and passes the range to `free_vmap_area_noflush()`. Lazy freeing batches address ranges under per-node lazy trees and increments `vmap_lazy_nr`; once the threshold from `lazy_max_pages()` is exceeded, `drain_vmap_work` purges them. Purging gathers lazy ranges, flushes a combined TLB span, releases KASAN shadow, returns small areas to node pools when allowed, and merges the rest into the global free tree.

The `vmalloc()` family flows through `__vmalloc_node_range_noprof()`. It validates size against total RAM, decides whether huge vmalloc mappings are allowed, reserves a `vm_struct` via `__get_vm_area_node()`, allocates a page pointer array, allocates backing pages with `vm_area_alloc_pages()`, maps the pages via `__vmap_pages_range()`, applies KASAN unpoison/tagging, clears `VM_UNINITIALIZED`, and registers the allocation with kmemleak. If huge mapping fails, the path falls back to base-page mappings.

`vfree()` handles interrupt context by queueing work through `vfree_atomic()`. In process context it removes the VM area, optionally resets direct-map permissions for `VM_FLUSH_RESET_PERMS`, frees all backing pages, releases the page array, and frees the `vm_struct`.

`vm_map_ram()` uses `vb_alloc()` for requests up to `VMAP_MAX_ALLOC` pages. `vb_alloc()` searches the current CPU's `vmap_block_queue` for available bitmap slots or creates a new `vmap_block`. Larger requests use a normal `vmap_area`. After address allocation, it maps the caller pages with `vmap_pages_range()`. `vm_unmap_ram()` either returns the slot to a `vmap_block` with dirty-range tracking or unmaps/frees a full vmap area.

Initialization is split between early and normal boot. `vm_area_add_early()` and `vm_area_register_early()` maintain an early sorted `vmlist` before `vmalloc_init()`. `vmalloc_init()` creates the `vmap_area` cache, initializes per-CPU deferred and `vmap_block` state, creates vmap nodes, imports early `vmlist` entries into busy trees, builds free-space ranges around them, sets `vmap_initialized`, and registers the vmap-node shrinker.

## Dependencies

This file depends on kernel memory-management primitives and architecture hooks:

- page table APIs from `linux/pgtable.h`, `asm/tlbflush.h`, and arch-specific huge-vmap support;
- allocator APIs from slab, page allocator, bulk page allocation, NUMA, mempolicy, and shrinkers;
- kernel containers and synchronization from lists, RB trees, augmented RB trees, xarray, RCU, llist, spinlocks, mutexes, workqueues, atomics, and notifiers;
- debugging/sanitizer hooks from KASAN, KMSAN, kmemleak, debug pagealloc, page owner, and lock/object free checking;
- memcg/page accounting through `mod_lruvec_page_state(..., NR_VMALLOC, ...)`;
- `/proc` and seq-file support for `vmallocinfo`;
- tracepoints from `trace/events/vmalloc.h`.

The file includes local `internal.h` and `pgalloc-track.h`, which provide mm-internal declarations and page-table allocation tracking used while modifying kernel mappings.

## Integration Points

`vmalloc.c` sits behind widely used kernel APIs declared through vmalloc headers. Module loaders, BPF, filesystems, drivers, percpu allocation, `/proc/kcore`, DMA/user mapping helpers, and debugging tools depend on its behavior. Its page-table operations affect the global kernel address space through `init_mm`, so architecture TLB/cache synchronization is part of the contract.

The allocator also integrates with:

- KASAN/KMSAN shadow population and poisoning for vmalloc mappings;
- kmemleak registration and scanning;
- reclaim through a shrinker that decays vmap node pools;
- vmap purge notifiers for subsystems that can release address space under pressure;
- `eventual` cleanup workqueues for deferred frees and failed partial allocations;
- `/proc/vmallocinfo` and printk object dumping for observability;
- user VMA insertion through `vm_insert_page()` for `VM_USERMAP` and `VM_DMA_COHERENT` areas.

## Risks

The highest-risk behavior is in address-space accounting and page-table lifetime. A missed flush, incorrect lazy purge transition, or stale busy/free tree entry can leave invalid TLB aliases, overlapping vmalloc ranges, or leaked virtual address space. The code mitigates this with augmented-tree invariants, fit classification, debug warnings, lazy flush thresholds, and serialized purge operations, but the concurrency surface is large.

Huge vmalloc support adds fallback complexity. Callers and helper APIs still often reason in base pages, while mappings may be installed at PMD/PUD/P4D granularity. `vmalloc_to_page()` and freeing paths deliberately preserve base-page semantics, but changes here can break drivers that inspect pages individually.

`vm_map_ram()` is optimized for short-lived mappings. Mixing long-lived and short-lived `vm_map_ram()` allocations can fragment vmalloc space, especially on 32-bit systems; the file documents this as a caller-visible risk.

Atomic and nonblocking contexts constrain cleanup and allocation. `vfree_atomic()` must defer safely, `alloc_vmap_area()` cannot run reclaim when blocking is disallowed, and page-table allocation scopes deliberately ignore some external GFP semantics to avoid recursion and OOM paths.

The `/proc/vmallocinfo` and `vread_iter()` paths read allocator state without making every allocation path pay for heavy locking. They rely on busy locks, `VM_UNINITIALIZED`, and memory barriers to avoid exposing partially initialized areas.

## Test and Build Signals

Build-time signals include extensive `CONFIG_*` coverage: `CONFIG_HAVE_ARCH_HUGE_VMALLOC`, `CONFIG_VMAP_PFN`, `CONFIG_SMP`, `CONFIG_PROC_FS`, `CONFIG_PRINTK`, KASAN/KMSAN, NUMA, DMA/DMA32 zones, and debug page allocation. Compilation across these configurations is important because many branches are conditional.

Runtime signals available from this file include tracepoints for allocation/free/purge activity, `/proc/vmallocinfo`, printk allocation dumps, `WARN_ON_ONCE()` diagnostics for invalid alignment/ranges/overlaps, and allocation failure warnings from `warn_alloc()`.

Relevant stress signals are repeated `vmalloc()`/`vfree()` under memory pressure, `vm_map_ram()` fragmentation and alias flushing, huge-vmalloc fallback, sparse area mapping/unmapping, user remapping via `remap_vmalloc_range*()`, percpu congruent allocation on SMP, and sanitizer-enabled boots. The file also exports `__vmalloc_node_noprof()` only for `CONFIG_TEST_VMALLOC_MODULE`, indicating the vmalloc test module is expected to exercise internal allocation paths for performance and stress.
