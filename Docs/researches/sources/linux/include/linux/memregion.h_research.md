# Research: sources/linux/include/linux/memregion.h

## Purpose
Declares memory-region ID allocation and optional CPU cache invalidation helpers for physical memory ranges.

## Important APIs/Data Structures
- `struct memregion_info` carries a target identifier and device association for a memory region.
- `memregion_alloc()` and `memregion_free()` allocate/free region IDs when `CONFIG_MEMREGION` is enabled; stubs return `-ENOMEM` or no-op otherwise.
- `cpu_cache_invalidate_memregion()` and `cpu_cache_has_invalidate_memregion()` expose architecture support for invalidating caches over a physical range.
- `cpu_cache_invalidate_all()` is a convenience wrapper over the full physical address space.

## Control Flow
Subsystems allocate a region ID for managed memory, use it as metadata with devices or ranges, and free it on teardown. Cache invalidation callers first check support or call the helper and handle `-EOPNOTSUPP` on unsupported architectures.

## Dependencies
Depends on GFP allocation flags, physical address types, sizes, device association, and architecture cache invalidation support.

## Integration Points
Integrates persistent/device memory region tracking and CPU cache maintenance paths. It is relevant to memory hotplug, CXL/NVDIMM-style ranges, and architectures requiring explicit cache invalidation for physical memory changes.

## Risks
Region ID allocation failure must be handled. Cache invalidating all memory is broad and potentially expensive; range invalidation must use correct physical start/length. Unsupported stubs require callers to avoid assuming cache maintenance exists.

## Test/Build Signals
Build signals include `CONFIG_MEMREGION` and architecture cache invalidation options. Runtime validation should cover ID allocation/free reuse, unsupported stubs, range invalidation error handling, and full-cache invalidation behavior where implemented.
