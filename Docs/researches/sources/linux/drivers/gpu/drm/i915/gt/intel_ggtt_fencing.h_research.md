# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.h

## Purpose
`intel_ggtt_fencing.h` declares the GGTT fence-register interface and defines the software record for each hardware fence register.

## Important APIs/data structures
The central type is `struct i915_fence_reg`, containing list linkage, owning GGTT, current VMA, atomic pin count, `i915_active` tracking, register id, dirty flag, and cached register fields for start, size, tiling, and stride. The header declares fence reservation, restore, swizzle save/restore, fence init/fini, and GT swizzling initialization helpers. It also defines `I965_FENCE_PAGE`.

## Control flow
Callers initialize all fence state with `intel_ggtt_init_fences()`, acquire or reserve fences through implementation-side VMA helpers and `i915_reserve_fence()`, restore hardware state with `intel_ggtt_restore_fences()` after resume/reset, and release global state through `intel_ggtt_fini_fences()`.

## Dependencies
The header includes list/types and `i915_active.h`, then forward-declares GEM objects, GGTTs, VMAs, GTs, and scatter-gather tables.

## Integration points
This interface is consumed by GGTT initialization/release code, GEM VMA pinning paths, vGPU support, suspend/resume, and legacy swizzle handling.

## Risks
The exposed structure is mutable by fence management internals, so callers must respect locking and ownership expectations from the implementation. Pin counts and active tracking must stay synchronized with VMA fence pointers.

## Test/build signals
Compilation catches users of the fence structure and function signatures. Runtime signals include fence init count, tiled object mapping behavior, vGPU reservation availability, and resume/reset restoration.
