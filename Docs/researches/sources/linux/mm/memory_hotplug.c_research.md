# Research: sources/linux/mm/memory_hotplug.c

## Purpose

`memory_hotplug.c` implements the core Linux memory hotplug and hotremove machinery for adding physical memory, creating memory block devices, onlining pages into zones, offlining pages out of allocator use, and removing memory from the kernel's resource and sparsemem views. It owns the global hotplug serialization helpers, the default onlining policy knobs, the `memmap_on_memory` support path, and the page/zone/node accounting updates that make hotplugged memory visible to the page allocator.

## Important APIs/Data Structures

- Global hotplug locking is exposed through `get_online_mems()`, `put_online_mems()`, `mem_hotplug_begin()`, and `mem_hotplug_done()`, backed by `mem_hotplug_lock` plus CPU hotplug read locking for write-side operations.
- Public add/remove APIs include `add_memory()`, `add_memory_driver_managed()`, `remove_memory()`, `offline_and_remove_memory()`, `try_online_node()`, `try_offline_node()`, `mhp_get_pluggable_range()`, and `mhp_range_allowed()`.
- Low-level sparsemem helpers are `__add_pages()`, `__remove_pages()`, `move_pfn_range_to_zone()`, `remove_pfn_range_from_zone()`, and `pfn_to_online_page()`.
- Onlining/offlining APIs are `online_pages()` and, under `CONFIG_MEMORY_HOTREMOVE`, `offline_pages()`.
- Policy and configuration state includes `mhp_default_online_type`, `movable_node_enabled`, `memmap_mode`, `online_policy`, `auto_movable_ratio`, and `auto_movable_numa_aware`.
- The memory onlining callback path is controlled by `online_page_callback`, `set_online_page_callback()`, `restore_online_page_callback()`, and `generic_online_page()`.
- Key data structures from other headers are `struct resource`, `struct memory_block`, `struct memory_group`, `struct zone`, `pg_data_t`, `struct vmem_altmap`, `struct mhp_params`, `struct memory_notify`, and `struct node_notify`.

## Control Flow

Adding normal memory starts in `add_memory()`, which takes `lock_device_hotplug()`, reserves a `System RAM` resource with `register_memory_resource()`, and calls `add_memory_resource()`. `add_memory_resource()` validates memory-block alignment, resolves memory-group IDs when requested, enters the hotplug write section, optionally updates memblock state, initializes or registers an offline node, then either uses `create_altmaps_and_memory_blocks()` for `MHP_MEMMAP_ON_MEMORY` or calls `arch_add_memory()` directly. Memory block devices are created after architecture memory add succeeds, sysfs node links and firmware map entries are updated, and default-onlining may call `device_online()` for each block.

Onlining memory is handled by `online_pages()`. It checks pageblock/section alignment, associates the PFN range with a selected zone via `move_pfn_range_to_zone()`, notifies node and memory hotplug listeners, increments isolated pageblock accounting, initializes zone pagesets when the zone becomes populated, frees pages through `online_pages_range()`, updates present-page and memory-group counters, rebuilds zonelists if needed, undoes isolation, shuffles the zone, updates watermarks, starts reclaim/compaction daemons, and emits `MEM_ONLINE`.

Zone selection flows through `zone_for_pfn_range()`. Explicit `MMOP_ONLINE_KERNEL` and `MMOP_ONLINE_MOVABLE` are direct. Automatic mode uses `auto_movable_zone_for_pfn()`, which evaluates system, NUMA, and memory-group movable-to-kernel ratios through `auto_movable_can_online_movable()` before choosing `ZONE_MOVABLE`; otherwise it falls back to a kernel zone chosen by `default_kernel_zone_for_pfn()` or `default_zone_for_pfn()`.

Offlining under `CONFIG_MEMORY_HOTREMOVE` starts in `offline_pages()`. It rejects ranges with holes or multiple zones, disables pcplists and LRU caching, isolates the pageblock range, sends node/memory notifiers, repeatedly scans for movable pages with `scan_movable_pages()` and migrates them via `do_migrate_range()`, dissolves free hugetlb folios, verifies isolation, removes isolated pages from the buddy, fixes zone/node accounting, stops node daemons if last memory is removed, emits `MEM_OFFLINE`, and shrinks the zone span. Failure paths undo isolation, re-enable caches, emit cancellation notifications, and report a reason string.

Removal starts in `remove_memory()` or `__remove_memory()`, both converging on `try_remove_memory()`. It verifies all memory blocks are offline, removes firmware map entries, enters hotplug write mode, removes memory block devices and architecture mappings, handles per-block altmaps if `memmap_on_memory` was used, updates memblock/resource state, and may offline the node.

## Dependencies

- Architecture hooks: `arch_add_memory()`, `arch_remove_memory()`, `arch_get_mappable_range()`, `arch_supports_memmap_on_memory()`, TLB/cache behavior, and `pgprot_mhp()`.
- Sparsemem and memmap management: `sparse_add_section()`, `sparse_remove_section()`, `vmem_altmap`, `memmap_init_range()`, section online/offline helpers, and `pfn_section_valid()`.
- Memory block/sysfs APIs: `create_memory_block_devices()`, `remove_memory_block_devices()`, `walk_memory_blocks()`, `find_memory_block()`, `register_memory_blocks_under_node_hotplug()`, and `device_online()/device_offline()`.
- Page allocator and VM subsystems: zones, page isolation, migration, compaction, kswapd, writeback rate limiting, hugetlb, debug pagealloc, KASAN zero shadow, and shuffle support.
- Optional configuration gates include `CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_MHP_MEMMAP_ON_MEMORY`, `CONFIG_NUMA`, `CONFIG_ZONE_DEVICE`, `CONFIG_CMA`, and `CONFIG_ARCH_KEEP_MEMBLOCK`.

## Integration Points

- Exports support driver and subsystem users: `add_memory`, `add_memory_driver_managed`, `remove_memory`, `offline_and_remove_memory`, `pfn_to_online_page`, `set_online_page_callback`, `restore_online_page_callback`, `generic_online_page`, `mhp_supports_memmap_on_memory`, and `mhp_get_pluggable_range`.
- Kernel command-line and module parameters include `memhp_default_state=`, `movable_node`, `memory_hotplug.memmap_on_memory`, `memory_hotplug.online_policy`, `memory_hotplug.auto_movable_ratio`, and `memory_hotplug.auto_movable_numa_aware`.
- The notifier chain is central: `memory_notify()` publishes `MEM_GOING_ONLINE`, `MEM_ONLINE`, `MEM_CANCEL_ONLINE`, `MEM_GOING_OFFLINE`, `MEM_OFFLINE`, and `MEM_CANCEL_OFFLINE`; `node_notify()` handles first/last-memory transitions.
- `memremap.c` relies on this file's `mhp_range_allowed()`, `move_pfn_range_to_zone()`, `remove_pfn_range_from_zone()`, `__remove_pages()`, and hotplug locks for `ZONE_DEVICE` page maps.
- Sysfs memory block state transitions call into `online_pages()` and `offline_pages()` indirectly via device online/offline paths.

## Risks

- Hotplug ordering is delicate: resources, memblock state, sparsemem sections, node state, memory block devices, notifier callbacks, and allocator visibility must roll forward and unwind in a consistent order.
- Offlining can fail or take a long time if pages are pinned, unmovable, hwpoisoned, huge, on pcplists, or race with allocation/freeing.
- `memmap_on_memory` consumes part of each hotplugged memory block for vmemmap backing; incorrect altmap accounting can leak or corrupt metadata pages.
- The auto-movable policy depends on present-page accounting and dynamic memory-group state, so wrong counters can produce persistent zone imbalance.
- Local source anomalies visible in this subset are build risks: a duplicated `for` line in `find_smallest_section_pfn()`, a duplicated `return true;` in `mhp_range_allowed()`, an extra `}` after `check_cpu_on_node()`, and a stray duplicated comment terminator in `auto_movable_can_online_movable()`.

## Test/Build Signals

- Built when `CONFIG_MEMORY_HOTPLUG` contributes `memory_hotplug.o`; hotremove-specific code requires `CONFIG_MEMORY_HOTREMOVE`.
- Relevant runtime signals are memory block sysfs online/offline operations, add/remove driver flows, notifier error injection, `memhp_default_state=`, `movable_node`, and `memory_hotplug.*` module parameters.
- Stress coverage should include adding memory to a new node, onlining to kernel and movable zones, auto-movable ratio decisions, offlining with movable and pinned pages, removing offline memory, rollback of `offline_and_remove_memory()`, and `memmap_on_memory` altmap add/remove.
- The current source should be compile-checked before behavioral testing because the visible duplicated/extra tokens in this file would likely break a normal C build if they are not intentional artifacts of the subset.
