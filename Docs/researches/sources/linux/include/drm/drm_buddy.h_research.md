# Research: sources/linux/include/drm/drm_buddy.h

## Purpose
This header exposes DRM-specific printing helpers for the kernel GPU buddy allocator. It lets DRM drivers dump allocator and block state through the DRM printer abstraction for debugfs or diagnostic output.

## Important APIs/data structures
- `drm_buddy_print(struct gpu_buddy *mm, struct drm_printer *p)` prints a whole GPU buddy allocator.
- `drm_buddy_block_print(struct gpu_buddy *mm, struct gpu_buddy_block *block, struct drm_printer *p)` prints a single allocator block.
- It depends on `struct gpu_buddy`, `struct gpu_buddy_block`, and `struct drm_printer`.

## Control flow
Driver debug code passes an allocator or block plus a configured DRM printer. The implementation walks the buddy allocator metadata and emits formatted state, typically for debugfs or logs.

## Dependencies
The header includes `linux/gpu_buddy.h` and forward declares `drm_printer`. It is only a DRM presentation layer over the generic GPU buddy allocator.

## Integration points
Memory managers in DRM drivers can call these helpers from debugfs show callbacks, error dumps, or self-test diagnostics to inspect VRAM/GTT allocation state.

## Risks
These helpers are observational, but callers must avoid racing allocator mutation unless the driver holds the allocator's lock or otherwise snapshots state safely. Dumping large allocators can produce substantial debug output.

## Test/build signals
Build coverage comes from DRM memory managers using GPU buddy allocation. Runtime signals include readable allocator dumps in debugfs and stable output under allocator stress tests or memory manager self-tests.
