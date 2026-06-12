# Research: sources/linux/mm/memblock.c

## Purpose

`memblock.c` implements the early-boot physical memory registry and allocator used before the normal slab and buddy allocators are fully available. It tracks usable memory, reserved allocations, and optional physical-memory maps as sorted arrays of `struct memblock_region` inside `struct memblock_type`. The file supports architecture setup (`memblock_add*()`, `memblock_set_node()`), early allocations (`memblock_phys_alloc*()`, `memblock_alloc*()` wrappers via included headers/macros), reservation/freeing, memory-limit trimming, NUMA range iteration, transition of free memory to the buddy allocator, named `reserve_mem=` boot parameters, optional kexec handover preservation, and debugfs exposure.

## Important APIs/Data Structures

- `struct memblock memblock`: global early-boot state with `memory`, `reserved`, `bottom_up`, and `current_limit`.
- `struct memblock_type physmem`: optional actual physical memory map under `CONFIG_HAVE_MEMBLOCK_PHYS_MAP`.
- Initial static region arrays: `memblock_memory_init_regions`, `memblock_reserved_init_regions`, and optional `memblock_physmem_init_regions`.
- Core mutation helpers: `memblock_add_range()`, `memblock_isolate_range()`, `memblock_remove_range()`, `memblock_insert_region()`, `memblock_remove_region()`, `memblock_merge_regions()`, and `memblock_double_array()`.
- Public setup/reservation APIs: `memblock_add_node()`, `memblock_add()`, `memblock_remove()`, `__memblock_reserve()`, `memblock_phys_free()`, `memblock_free()`, and optional `memblock_physmem_add()`.
- Flag APIs: `memblock_mark_hotplug()`, `memblock_clear_hotplug()`, `memblock_mark_mirror()`, `memblock_mark_nomap()`, `memblock_clear_nomap()`, `memblock_reserved_mark_noinit()`, `memblock_reserved_mark_kern()`, `memblock_mark_kho_scratch()`, and `memblock_clear_kho_scratch()`.
- Iteration APIs: `__next_mem_range()`, `__next_mem_range_rev()`, and `__next_mem_pfn_range()` back the public `for_each_*mem*range*` macros.
- Allocation APIs: `memblock_alloc_range_nid()`, `memblock_phys_alloc_range()`, `memblock_phys_alloc_try_nid()`, `memblock_alloc_exact_nid_raw()`, `memblock_alloc_try_nid_raw()`, `memblock_alloc_try_nid()`, and `__memblock_alloc_or_panic()`.
- Transition/query APIs: `memblock_free_all()`, `reset_all_zones_managed_pages()`, `memblock_phys_mem_size()`, `memblock_reserved_size()`, `memblock_estimated_nr_free_pages()`, `memblock_start_of_DRAM()`, `memblock_end_of_DRAM()`, `memblock_is_reserved()`, `memblock_is_memory()`, `memblock_is_map_memory()`, `memblock_is_region_memory()`, and `memblock_is_region_reserved()`.
- Named reservation table: fixed-size `reserved_mem_table[]` guarded by `reserve_mem_lock`, exposed through `reserve_mem_find_by_name()` and `reserve_mem_release_by_name()`.

## Control Flow

Architecture code first populates memory ranges with `memblock_add()` or `memblock_add_node()`. `memblock_add_range()` handles overlap-tolerant insertion in two phases: count needed split regions, resize if required, then insert missing spans and merge compatible neighbors. Region array growth is delegated to `memblock_double_array()`, which may allocate from slab after slab is available or from memblock itself before then, reserving the new array to avoid reuse.

Reservations are tracked in the same sorted-region model through `__memblock_reserve()` and freed by `memblock_phys_free()`/`memblock_free()`. Range removal and flag changes first call `memblock_isolate_range()` so the target interval aligns with region boundaries, then remove or modify the isolated regions and merge neighbors. This isolate-then-edit pattern is central to correctness for partial ranges.

Allocation runs through `memblock_alloc_range_nid()`. It rejects late use after slab initialization with a warning and fallback `kzalloc_node()`, normalizes a missing alignment, searches a free range by node and flags, reserves it as `MEMBLOCK_RSRV_KERN`, optionally falls back to any node, then retries without `MEMBLOCK_MIRROR` if mirrored allocation fails. Successful allocations are kmemleak-registered unless explicitly suppressed and passed through `accept_memory()` for platforms requiring guest-memory acceptance. Virtual-address allocation wrappers call `memblock_alloc_internal()`, which applies `current_limit` and can retry without a lower bound.

Free range iteration uses `__next_mem_range()` and `__next_mem_range_rev()` to intersect a source type, normally `memory`, with gaps around an exclusion type, normally `reserved`. `should_skip_region()` filters node mismatch, hotplug, mirror, NOMAP, driver-managed, and KHO scratch-only constraints.

Late boot calls `memblock_free_all()`. It frees unused memmap sections where supported, resets zone managed page counters, clears KHO scratch-only allocation mode, initializes reserved page metadata, and frees remaining low memory ranges to the buddy allocator through `__free_memory_core()`.

The `reserve_mem=` boot option parses `size:align:name`, validates name capacity and uniqueness, attempts KHO revival when enabled, otherwise allocates a memblock-backed reservation and records it in `reserved_mem_table[]`. Debugfs initialization exposes live memblock arrays when retained and exposes named reserve-memory entries when present.

## Dependencies

This file depends heavily on kernel boot-memory headers and helpers from `<linux/memblock.h>`, `<linux/init.h>`, `<linux/pfn.h>`, `<linux/slab.h>`, `<linux/kmemleak.h>`, `<linux/debugfs.h>`, `<linux/seq_file.h>`, architecture section/address conversion helpers, and local `"internal.h"`. Conditional dependencies include NUMA node helpers, deferred page initialization, SPARSEMEM/VMEMMAP memory-map layout, KASAN tag reset, confidential-computing memory acceptance, kexec handover FDT APIs, and debugfs.

## Integration Points

- Architecture boot setup supplies memory topology and NUMA assignment through the add/set-node APIs.
- Early kernel subsystems allocate physical or virtual memory from `memblock_alloc*()` before normal allocators are ready.
- Page allocator bring-up consumes memblock state through `memblock_free_all()` and `memmap_init_reserved_pages()`.
- NUMA and reclaim setup use `for_each_mem_pfn_range()` and range iterators driven by this file.
- Kmemleak, KASAN, deferred struct page initialization, hotplug, mirrored memory, NOMAP regions, driver-managed memory, KHO scratch memory, and memory limits all alter allocation or iteration semantics.
- `reserve_mem_find_by_name()` is exported with GPL visibility for later kernel users that need to find boot-time named reservations.
- `early_param("memblock", ...)`, `__setup("reserve_mem=", ...)`, `late_initcall(reserve_mem_init)`, and `__initcall(memblock_init_debugfs)` connect the implementation to boot parameters and initialization ordering.

## Risks

- Region arithmetic is sensitive to overflow; most paths call `memblock_cap_size()`, but new callers must preserve half-open interval assumptions.
- Array resizing before all reserved areas are known can corrupt boot reservations; `memblock_double_array()` intentionally panics unless `memblock_allow_resize()` has enabled growth.
- The global arrays rely on sorted, non-overlapping, mergeable-region invariants. Skipping `memblock_isolate_range()` before flag or node edits would break those invariants.
- Allocation direction, `current_limit`, node fallback, mirror fallback, and KHO scratch filtering interact; a local change can silently alter boot placement.
- `memblock_discard()` invalidates retained pointers when `CONFIG_ARCH_KEEP_MEMBLOCK` is off, leaving only `physmem` retained on supporting architectures.
- `reserve_mem=` has a fixed eight-entry table and sixteen-byte names; boot parameters beyond those limits fail early.
- `memblock_free_all()` permanently hands pages to the buddy allocator; any new late memblock usage after this point must handle slab fallback or retained-state configurations explicitly.

## Test/Build Signals

- Compile-time coverage is dominated by configuration matrices: `CONFIG_NUMA`, `CONFIG_ARCH_KEEP_MEMBLOCK`, `CONFIG_HAVE_MEMBLOCK_PHYS_MAP`, `CONFIG_MEMBLOCK_KHO_SCRATCH`, `CONFIG_KEXEC_HANDOVER`, `CONFIG_DEBUG_FS`, `CONFIG_DEFERRED_STRUCT_PAGE_INIT`, and memory-model options.
- Runtime assertions include `BUG_ON()`, `WARN_ON()`, `WARN_ON_ONCE()`, and boot logs from `memblock_dbg()` when `memblock=debug` is passed.
- Useful boot-time signals include successful parsing of `reserve_mem=`, absence of memblock array resize panics, correct debugfs `memblock/` output when enabled, and normal progression through `memblock_free_all()` without reserved-page or deferred-init warnings.
- There is no local self-test harness in this file; validation is mainly by kernel boot on representative memory maps, NUMA layouts, memory limits, hotplug/NOMAP regions, and optional KHO handover flows.
