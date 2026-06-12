# Research: sources/linux/drivers/gpu/drm/i915/i915_deps.h

## Purpose
`i915_deps.h` declares the dependency-fence collector used to gather and synchronize dma-fence dependencies.

## Important APIs/Data Structures
- Defines `struct i915_deps` with inline `single` fence storage, `fences` pointer, `num_deps`, `fences_size`, and allocation `gfp`.
- Declares lifecycle functions `i915_deps_init()` and `i915_deps_fini()`.
- Declares add/sync functions `i915_deps_add_dependency()`, `i915_deps_add_resv()`, and `i915_deps_sync()`.

## Control Flow
The header encodes the required lifecycle: initialize, add explicit fences or reservation-object fences, optionally sync, then finalize.

## Dependencies
- Includes `<linux/types.h>` for `gfp_t`.
- Forward-declares `ttm_operation_ctx`, `dma_fence`, and `dma_resv`.
- Implementation depends on dma-fence, dma-resv, and TTM wait policy.

## Integration Points
- Included by migration or memory-management code that needs to collect fences without exposing the array-management implementation.
- The structure is stack-embeddable and has inline capacity for one fence to avoid allocation in the common case.

## Risks
- Callers own lifecycle correctness; failing to call `i915_deps_fini()` leaks fence references.
- Reusing a finalized structure without reinitialization is unsafe because the implementation does not reset all public fields in `fini`.
- The `single` inline slot and `fences` pointer relationship must be preserved.

## Test/Build Signals
- Compile users should not require full definitions of TTM or dma-resv types until calling implementation functions.
- Functional test signals are described in the `i915_deps.c` report.
