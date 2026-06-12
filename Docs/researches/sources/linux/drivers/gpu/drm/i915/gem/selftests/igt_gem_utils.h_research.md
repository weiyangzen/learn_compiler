# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.h

## Purpose
This header declares GEM selftest utility functions and provides a small lock wrapper for moving VMAs to an active request.

## Important APIs/Data Structures
Declarations cover `igt_request_alloc()`, `igt_emit_store_dw()`, and `igt_gpu_fill_dw()`. The inline helper `igt_vma_move_to_active_unlocked()` locks a VMA, calls `i915_vma_move_to_active()`, unlocks, and returns the error code.

## Control Flow
The header itself has no runtime driver flow beyond the inline wrapper. Callers include this file when they need request creation or GPU fill support from `igt_gem_utils.c`.

## Dependencies
It includes Linux integer types and `i915_vma.h`, and forward-declares request, context, VMA, intel context, and engine structures.

## Integration Points
The inline wrapper provides a consistent selftest-side integration with VMA active tracking while avoiding open-coded lock/unlock pairs in each test.

## Risks
Callers must still pass valid, appropriately pinned VMAs and live requests. Misuse can serialize incorrectly if the caller already holds incompatible locks.

## Test/Build Signals
Build signals are clean declarations matching the C file definitions and successful inline compilation in selftests. Runtime signals come indirectly from tests using these helpers without active-tracking or lock assertion failures.
