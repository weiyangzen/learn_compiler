# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_tiling.h

## Purpose
This header exposes the small tiling helper interface needed outside the tiling ioctl implementation.

## Important APIs/Data Structures
It declares `i915_gem_object_needs_bit17_swizzle()`, `i915_gem_fence_size()`, and `i915_gem_fence_alignment()`. It forward-declares `drm_i915_gem_object` and `drm_i915_private`.

## Control Flow
There is no executable control flow. The declared helpers are used by callers that need to reason about fence constraints or old-platform swizzle requirements without depending on ioctl code.

## Dependencies
It includes Linux types only. The implementation depends on object and device internals, but those are intentionally hidden from this header.

## Integration Points
Shmem and physical page paths use the swizzle helper to decide whether page data needs bit-17 handling or whether physical backing is invalid. GGTT/VMA code can use fence size and alignment helpers for tiled mappings.

## Risks
The helper declarations encode generation-specific behavior behind simple signatures. Callers must pass a valid object/device and a nonzero size/stride according to implementation assumptions.

## Test/Build Signals
Compilation of shmem, phys, and tiling implementation validates this header. Runtime tests for tiled objects and fence placement validate behavior behind the declarations.
