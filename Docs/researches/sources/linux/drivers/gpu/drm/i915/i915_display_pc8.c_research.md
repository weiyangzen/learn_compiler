# Research: sources/linux/drivers/gpu/drm/i915/i915_display_pc8.c

## Purpose
`i915_display_pc8.c` implements the i915 display PC8 blocking interface. It prevents or allows entry into the PC8 low-power state by taking or releasing GT forcewake.

## Important APIs/Data Structures
- Exports `const struct intel_display_pc8_interface i915_display_pc8_interface`.
- Implements `.block` as `i915_display_pc8_block()` and `.unblock` as `i915_display_pc8_unblock()`.
- Both callbacks convert `drm_device` to `drm_i915_private` and use `struct intel_uncore`.

## Control Flow
Calling `.block` obtains `FORCEWAKE_ALL` through `intel_uncore_forcewake_get()`, keeping hardware awake and preventing PC8. Calling `.unblock` releases it through `intel_uncore_forcewake_put()`.

## Dependencies
- Depends on `drm/intel/display_parent_interface.h` for the interface type.
- Uses `i915_drv.h` for `to_i915()` and `intel_uncore.h` for forcewake APIs and `FORCEWAKE_ALL`.

## Integration Points
- Display code can call this parent-interface hook around sequences that must not run while the GPU is in PC8.
- The implementation is intentionally small and delegates power-state mechanics to uncore forcewake.

## Risks
- Block/unblock calls must be balanced; leaks keep hardware awake, while premature unblock may allow PC8 during sensitive display operations.
- Forcewake scope is broad (`FORCEWAKE_ALL`), so unnecessary long holds can increase power use.

## Test/Build Signals
- Build/link success verifies the display PC8 interface symbol.
- Runtime signals include balanced forcewake reference counts and display operations that remain stable across PC8-sensitive paths.
