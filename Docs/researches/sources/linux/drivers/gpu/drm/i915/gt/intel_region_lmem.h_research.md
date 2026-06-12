# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_region_lmem.h

## Purpose
`intel_region_lmem.h` declares the GT entry point for setting up local memory.

## Important APIs/Data Structures
- Forward declaration: `struct intel_gt`.
- `intel_gt_setup_lmem(struct intel_gt *gt)` returns an `intel_memory_region *` for LMEM or an error pointer.

## Control Flow
The header itself has no executable flow. GT initialization calls the function and stores/destroys the returned memory region according to broader GT/GEM lifecycle.

## Dependencies
The header forward-declares only `struct intel_gt`; the return type relies on callers already knowing `struct intel_memory_region` or treating it opaquely.

## Integration Points
GT setup, GEM memory-region registration, and LMEM allocation paths use this declaration. The implementation is in `intel_region_lmem.c`.

## Risks
Callers must handle error pointers for non-DGFX or invalid BAR setups. The intentionally small header means all policy lives in the implementation.

## Test/Build Signals
Build coverage comes from GT initialization. Runtime validation is successful LMEM discovery and memory-region registration on discrete platforms.
