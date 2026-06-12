# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_llc.h

## Purpose
`intel_llc.h` exposes the small lifecycle API for LLC/ring-frequency configuration owned by the GT.

## Important APIs/Data Structures
- Forward declaration: `struct intel_llc`.
- `intel_llc_enable(struct intel_llc *llc)` enables or programs LLC-related frequency state.
- `intel_llc_disable(struct intel_llc *llc)` disables or tears down that state, though the implementation currently has no hardware action.

## Control Flow
The header provides only declarations. GT power management calls enable when hardware programming should be applied and disable during shutdown or suspend-style cleanup.

## Dependencies
The header has no include dependencies beyond its include guard and forward declaration. Implementation dependencies live in `intel_llc.c`.

## Integration Points
`struct intel_gt` embeds `struct intel_llc` through `intel_llc_types.h`; GT lifecycle code calls these functions. The API is intentionally narrow, so callers do not manipulate frequency table details directly.

## Risks
The empty type and narrow API make ownership implicit: callers must pass the `intel_gt.llc` instance so `container_of()` in the implementation can recover the GT. Passing an unrelated object would corrupt the container relationship.

## Test/Build Signals
Compilation validates users include the header for enable/disable declarations. Runtime validation comes from GT init paths reaching `intel_llc_enable()` on supported platforms.
