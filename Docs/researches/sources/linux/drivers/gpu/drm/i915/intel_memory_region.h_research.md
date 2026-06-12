# Research: sources/linux/drivers/gpu/drm/i915/intel_memory_region.h

## Purpose
This header defines the i915 memory-region abstraction used by GEM and TTM backends. It names memory types, region IDs, region operations, region state, iteration helpers, and public management APIs.

## Important APIs/Data Structures
- `enum intel_memory_type` maps i915 region types to UAPI system/device classes plus stolen and mock variants.
- `enum intel_region_id` indexes `i915->mm.regions`.
- `for_each_memory_region()` iterates populated region slots.
- `struct intel_memory_region_ops` supplies backend `init`, `release`, and `init_object` callbacks.
- `struct intel_memory_region` stores resource ranges, I/O mapping, page size, type/instance, names, object list, range-manager flag, and backend-private state.
- Public helpers cover lookup, create/destroy, hardware probe, release, naming, reserve, debug, availability, and system-memory setup.

## Control Flow
Backends create regions with a type, instance, resource range, I/O range, and ops table. The driver registers these regions in its region array during hardware probe, object creation routes through `ops->init_object`, and driver release destroys each region after object lists drain.

## Dependencies
- Linux `ioport`, mutex, and `io_mapping` support.
- DRM mm and i915 UAPI memory class definitions.
- Forward declarations for GEM objects, DRM printers, sg tables, and TTM resources.

## Integration Points
- Memory-region masks in `intel_device_info` determine which region IDs hardware probe attempts.
- GEM object backends use `init_object` to allocate storage from a selected region.
- TTM region code consumes `region_private`, `is_range_manager`, and resource ranges.
- User-visible memory class/instance names derive from `type` and `instance`.

## Risks
- Region ID order must match users of `i915->mm.regions` and `intel_region_map` in the implementation.
- Region object-list locking must be respected during object lifetime changes.
- `private` hides regions from userspace; incorrect setting can expose reserved memory or hide valid memory.
- Fixed-size `name` and `uabi_name` buffers require careful formatting.

## Test/Build Signals
- Selftest-only APIs in related TTM code can allocate/free resources from regions.
- Debug functions expose manager state and total size through DRM printers.
