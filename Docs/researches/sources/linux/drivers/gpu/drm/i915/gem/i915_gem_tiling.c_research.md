# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_tiling.c

## Purpose
This file implements GEM tiling metadata and the set/get tiling ioctls. It validates X/Y tiling constraints, computes fence size/alignment requirements, updates GGTT VMA fence metadata, handles legacy bit-6/bit-17 swizzling, and preserves the userspace ABI around reported swizzle modes.

## Important APIs/Data Structures
Public helpers are `i915_gem_fence_size()`, `i915_gem_fence_alignment()`, `i915_gem_object_needs_bit17_swizzle()`, `i915_gem_object_set_tiling()`, `i915_gem_set_tiling_ioctl()`, and `i915_gem_get_tiling_ioctl()`. Important state includes `obj->tiling_and_stride`, `obj->bit_17`, VMA `fence_size`/`fence_alignment`, GGTT swizzle fields, and `GEM_QUIRK_PIN_SWIZZLED_PAGES`.

## Control Flow
The validation path accepts linear tiling, rejects unsupported tiling modes, checks generation-specific stride limits, enforces power-of-two stride on older hardware, and verifies tile-width alignment. Setting tiling looks up the object, rejects proxy/framebuffer changes, normalizes unknown swizzle to linear, locks the object, unbinds GGTT VMAs that no longer satisfy fence constraints, updates shrinkability for swizzled-page quirks, refreshes VMA fence metadata, stores the packed tiling/stride value, allocates or frees bit-17 tracking storage, unlocks, and drops GTT mmap state so fences are reacquired.

Getting tiling performs an RCU lookup, reads current tiling, maps it to the platform swizzle mode, hides bit-17 details from userspace, and reports unknown physical swizzle when pages must be pinned for swizzle safety.

## Dependencies
The file depends on i915 object/VMA locking, GGTT fence support, platform generation macros, UAPI tiling structs, mmap offset release, and tiling/swizzle definitions from i915 headers.

## Integration Points
Userspace calls the set/get ioctl handlers. GTT binding and fence allocation rely on `i915_gem_fence_size()` and alignment outputs. Shmem page release uses bit-17 tracking when objects require swizzle save/restore.

## Risks
Changing tiling while an object is used as a framebuffer is forbidden to avoid display corruption. Swizzling behavior on old platforms is subtle; failing to pin or save bit-17 state can corrupt tiled data after swapping. Existing ABI hides some hardware swizzle modes, so reporting changes can break old userspace.

## Test/Build Signals
Runtime coverage includes tiling ioctl tests, GGTT fence tests, legacy swizzle platforms, framebuffer rejection, and mmap/fence reacquire behavior. Build coverage requires UAPI tiling structs and fence register constants.
