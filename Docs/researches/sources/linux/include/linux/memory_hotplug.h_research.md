# Research: sources/linux/include/linux/memory_hotplug.h

## Purpose
Declares memory hotplug internals for adding, onlining, offlining, and removing physical memory. It defines online modes, add-memory flags, memmap-on-memory parameters, zone/node resize locking, and architecture hooks.

## Important APIs/Data Structures
- `enum mmop` selects offline, default online, kernel-zone online, or movable-zone online behavior.
- `mhp_t` flags include `MHP_MERGE_RESOURCE`, `MHP_MEMMAP_ON_MEMORY`, and `MHP_NID_IS_MGID`.
- `struct mhp_params` carries pgprot, altmap, and memory-group context for hot-added ranges.
- APIs cover range allowance, pluggable range discovery, online/offline pages, add/remove memory, sparse section add/remove, zone movement, linear mapping creation/removal, and default online type.
- Lock helpers protect zone spans, pgdat resize, kswapd state, and global online memory operations.
- Disabled hotplug configs provide no-op or unsupported stubs.

## Control Flow
Hotplug code validates a range, creates mappings and memmap, adds sparse sections, creates memory block devices, onlines pages into a selected zone, and notifies subsystems. Offline/remove reverses this by isolating pages, removing sections/devices, updating zones, and possibly offlining nodes.

## Dependencies
Includes mmzone, spinlocks, notifiers, and bug helpers. Depends on pages, zones, pgdat, resources, memory groups, vmem altmaps, dev_pagemaps, sparsemem, and architecture mapping hooks.

## Integration Points
Integrates ACPI/CXL/virtio/platform memory hotplug, memory block sysfs, zones, NUMA nodes, sparse memory sections, memmap-on-memory, and architecture linear map management.

## Risks
Hotplug ordering is fragile: mappings, memmap initialization, zone accounting, notifiers, and sysfs devices must stay synchronized. `MHP_MERGE_RESOURCE` can invalidate resource pointers after success. Memmap-on-memory alignment and altmap handling must be correct or metadata can overlap usable memory.

## Test/Build Signals
Build signals include hotplug, sparsemem, NUMA, and architecture hook configs. Runtime validation should cover add/online/offline/remove cycles, movable/kernel online modes, memmap-on-memory, resource merge behavior, node on/offline, and failure rollback.
