# Research: sources/linux/kernel/resource.c

## Purpose
`resource.c` implements the kernel's generic I/O port and physical memory resource tree management. It owns the global roots `ioport_resource`, `iomem_resource`, and `soft_reserve_resource`, exposes allocation/request/release/insert/walk helpers, backs `/proc/ioports` and `/proc/iomem`, supports `/dev/mem` safety decisions, and provides special handling for hotplug, CXL/free memory ranges, strict iomem revocation, and device-managed resource lifetime.

## Important APIs and Data Structures
- `struct resource` trees are ordered by `start` under each parent and linked with `parent`, `child`, and `sibling`.
- Global roots: `ioport_resource`, `iomem_resource`, and `soft_reserve_resource`.
- `resource_lock` is a global rwlock protecting tree topology and range updates.
- Core request/release APIs include `request_resource_conflict()`, `request_resource()`, `release_resource()`, `__request_region()`, and `__release_region()`.
- Tree reshaping APIs include `insert_resource_conflict()`, `insert_resource()`, `insert_resource_expand_to_fit()`, `remove_resource()`, `adjust_resource()`, and `release_child_resources()`.
- Search and walk APIs include `walk_iomem_res_desc()`, `walk_soft_reserve_res()`, `walk_system_ram_res()`, `walk_system_ram_res_rev()`, `walk_mem_res()`, `walk_system_ram_range()`, `page_is_ram()`, `region_intersects()`, and `region_intersects_soft_reserve()`.
- Allocation helpers include `find_resource_space()`, `allocate_resource()`, `lookup_resource()`, `resource_alignment()`, `alloc_free_mem_region()`, `request_free_mem_region()`, and `devm_request_free_mem_region()` when configured.
- Device-managed wrappers include `devm_request_resource()`, `devm_release_resource()`, `__devm_request_region()`, and `__devm_release_region()`.

## Control Flow
Resource traversal uses `next_resource()` and `for_each_resource()` for preorder tree walks. `/proc` seq-file operations take `resource_lock` for reads, walk descendants of the selected root, and hide addresses from readers lacking `CAP_SYS_ADMIN`.

Insertion starts in `__request_resource()`: bounds are checked against the parent, then siblings are scanned until a non-overlapping position is found or a conflicting resource is returned. `__release_resource()` unlinks a node and either drops children or promotes them to the removed node's parent depending on the caller's `release_child` mode.

Walking APIs call `find_next_res()` repeatedly. `find_next_res()` skips children until a top-level overlap is found, then descends to find a matching flag/descriptor range and returns the clipped overlap. Reverse system RAM walking first records matches into a growable array and then calls the callback from high address to low address.

Allocation uses `__find_resource_space()` to scan holes between children, clip them to constraints, apply architecture reservations and alignment callbacks, then assign `new->start` and `new->end`. `allocate_resource()` either inserts a fresh resource or delegates to `reallocate_resource()` for already-parented resources.

`__insert_resource()` handles producer-side insertion where existing resources fully covered by the new range become children of the new resource. `remove_resource()` reverses that relationship by promoting children. `insert_resource_expand_to_fit()` repeatedly expands the new range until conflicts are covered or insertion succeeds.

Region request compatibility helpers allocate a `struct resource`, call `__request_region_locked()`, support `IORESOURCE_MUXED` wait/retry behavior, and revoke existing iomem mappings after successful `iomem_resource` claims. Release scans for the exact busy child, unlinks it, wakes muxed waiters, and frees it.

Hot-remove code can shrink or split a busy memory resource and reparent split children. Hotplug merge code marks mergeable System RAM resources and coalesces adjacent compatible entries. Free-memory-region helpers scan holes in ascending or descending order, either insert a placeholder resource or request a busy region, and optionally attach devres cleanup.

## Dependencies
This file depends on Linux resource definitions from `linux/ioport.h` and `linux/resource_ext.h`, memory allocation helpers, procfs/seq-file APIs, pseudo filesystem helpers, devres, mm/page/PFN helpers, wait queues, spin/rw locks, Kconfig guards for procfs, memory hotplug/hotremove, strict devmem, and free-region support. Architecture hooks can override `arch_remove_reservations()` and `page_is_ram()`.

## Integration Points
Drivers, firmware parsers, bus code, memory hotplug, CXL, `/dev/mem`, procfs, and device-private memory allocation all integrate through this file. Exports are a mix of generic symbols, GPL-only symbols, and a namespaced CXL export. `iomem_init_inode()` publishes a pseudo-inode used by strict iomem revocation; `/proc/ioports` and `/proc/iomem` are registered at init time.

## Risks
The resource tree is globally serialized; missed locking or direct field mutation can corrupt parent/child/sibling topology. Range arithmetic is overflow-prone, especially inclusive end addresses and `start + size - 1`. `release_mem_region_adjustable()` has constrained child-reparenting assumptions after splits. `insert_resource_expand_to_fit()` can widen resources in response to conflicts, which is intentional but can surprise callers. Strict iomem behavior depends on configuration and boot parameters, so mapping revocation and exclusivity checks differ across builds.

## Test and Build Signals
`resource_kunit.c` directly tests union, intersection, and nested `region_intersects()` behavior. Build coverage is gated by many configs: `CONFIG_PROC_FS`, `CONFIG_IO_STRICT_DEVMEM`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_GET_FREE_REGION`, and `CONFIG_STRICT_DEVMEM`. Runtime signals include procfs resource output, warnings for nonexistent release, sanity-check warnings for spanning iomem mappings, and KUnit failures around resource range classification.
