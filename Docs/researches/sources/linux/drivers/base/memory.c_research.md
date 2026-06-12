# Research: sources/linux/drivers/base/memory.c

## Purpose
This file implements the driver-core representation of physical memory blocks for Linux memory hotplug. It exposes memory blocks and global memory-hotplug controls in sysfs, tracks blocks and memory groups in xarrays, and bridges userspace hotplug requests to the core `online_pages()`, `offline_pages()`, and memory-add/remove paths.

## Important APIs/Data Structures
- `struct memory_block`: per-block device state, including section range, node id, zone, online state, optional `vmem_altmap`, and poison accounting.
- `memory_subsys`: bus-like subsystem named `memory` with `.online` and `.offline` hooks.
- `memory_blocks`: xarray keyed by block id for fast block lookup.
- `memory_groups`: xarray keyed by memory-group id, with a mark for dynamic groups.
- Exported APIs: `register_memory_notifier()`, `unregister_memory_notifier()`, `memory_block_size_bytes()`, `find_memory_block*()`, `create_memory_block_devices()`, `remove_memory_block_devices()`, `walk_memory_blocks()`, `for_each_memory_block()`, `memory_group_register_*()`, `memory_group_unregister()`.
- Sysfs attributes: per-block `phys_index`, `state`, `phys_device`, `removable`, optional `valid_zones`; root-level `block_size_bytes`, `auto_online_blocks`, optional `probe`, `soft_offline_page`, `hard_offline_page`, `crash_hotplug`.

## Control Flow
- Boot/setup flow:
  `memory_dev_init()` validates block size, computes `sections_per_block`, registers the `memory` subsystem, then walks present sections and creates one `memory_block` device per block.
- Online/offline flow:
  `state_store()` parses the requested mode, takes the hotplug sysfs lock, sets `mem->online_type` for online requests, and dispatches to `device_online()` or `device_offline()`.
- Device online path:
  `memory_subsys_online()` normalizes the default online type and calls `memory_block_change_state()`, which updates transient state and delegates to `memory_block_online()`.
- Device offline path:
  `memory_subsys_offline()` calls `memory_block_change_state()` toward `MEM_OFFLINE`, which delegates to `memory_block_offline()`.
- Block onlining:
  `memory_block_online()` computes the PFN range, resolves the target zone via `zone_for_pfn_range()`, optionally initializes vmemmap-on-memory metadata, calls `online_pages()`, then accounts vmemmap pages and stores the resolved zone.
- Block offlining:
  `memory_block_offline()` requires a single-zone block, unaccounts optional vmemmap pages first, calls `offline_pages()`, restores accounting on failure, deinitializes vmemmap metadata on success, and clears `mem->zone`.
- Block lifecycle:
  `create_memory_block_devices()` creates offline block devices over an aligned range and unwinds partial failures; `remove_memory_block_devices()` removes block-node links, poison accounting, xarray entries, and device objects.
- Memory groups:
  `memory_group_register()` allocates and indexes a copied `struct memory_group`; the static and dynamic helpers validate group-specific parameters before registration.

## Dependencies
- Memory hotplug core: `online_pages()`, `offline_pages()`, `__add_memory()`, `mem_hotplug_begin()/done()`.
- Sparse memory and section helpers: `for_each_present_section_nr`, `section_nr_to_pfn()`, `memory_block_id()`.
- Zone/node helpers: `zone_for_pfn_range()`, `adjust_present_page_count()`, `NODE_DATA()`.
- Driver core and sysfs: `subsys_system_register()`, `device_register()`, `device_online()`, `device_offline()`.
- XArray and notifier infrastructure.
- Optional features are gated by config: `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_ARCH_MEMORY_PROBE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_CRASH_HOTPLUG`, `CONFIG_NUMA`.

## Integration Points
- NUMA integration is explicit through `memory_block_add_nid_early()` and `unregister_memory_block_under_nodes()`, which are consumed by node-topology code.
- Architecture code may override `memory_block_size_bytes()` and `arch_get_memory_phys_device()`.
- Userspace drives hotplug through the `state`, `probe`, `auto_online_blocks`, and fault-injection sysfs files.
- Memory-hotplug core can associate added memory with a `memory_group`, allowing DIMM-like static grouping or unit-based dynamic grouping.
- Failure management hooks update per-block poison counters with `memblk_nr_poison_inc()` and `memblk_nr_poison_sub()`.

## Risks
- Offlining only works cleanly for blocks that resolve to a single zone; blocks spanning multiple zones intentionally become non-offlinable through `mem->zone == NULL`.
- State changes depend on the global hotplug lock plus per-device serialization; callers bypassing those expectations risk stale `online_type` or state transitions.
- Memory-group unregister rejects non-empty groups, so leaked block membership prevents teardown.
- Vmemmap-on-memory accounting has a two-phase init/deinit path; failures here can leave subtle accounting or metadata issues if surrounding code changes.
- The legacy `removable` and `phys_device` sysfs semantics are intentionally approximate and should not be treated as authoritative capability signals.

## Test/Build Signals
- The file is always part of the base driver core for memory hotplug-capable kernels and exports multiple GPL symbols consumed by hotplug and NUMA code.
- Config-gated branches provide useful coverage targets:
  `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_ARCH_MEMORY_PROBE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_CRASH_HOTPLUG`, and `CONFIG_NUMA`.
- The strongest behavioral signals are sysfs-driven:
  writing `state`, reading `valid_zones`, creating/removing block devices through hotplug, and exercising poison/fault interfaces where enabled.
