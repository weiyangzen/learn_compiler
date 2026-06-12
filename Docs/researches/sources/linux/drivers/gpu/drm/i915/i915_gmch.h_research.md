# Research: sources/linux/drivers/gpu/drm/i915/i915_gmch.h

## Purpose
This header declares GMCH bridge and MCHBAR setup helpers used by the i915 MMIO probe path.

## Important APIs/Data Structures
- `i915_gmch_bridge_setup(struct drm_i915_private *i915)`
- `i915_gmch_bar_setup(struct drm_i915_private *i915)`
- `i915_gmch_bar_teardown(struct drm_i915_private *i915)`

## Control Flow
No control flow is implemented here. Call order is expected to be bridge setup first, MCHBAR setup during MMIO probe, and teardown during MMIO release.

## Dependencies
Only `struct drm_i915_private` is forward declared, keeping the header lightweight.

## Integration Points
`i915_driver.c` includes this header for MMIO probe/release. Legacy frequency and memory-register users depend indirectly on the setup having run.

## Risks
Skipping teardown after i915-enabled MCHBAR can leak resources or leave chipset state modified. Calling setup before bridge discovery would leave `i915->gmch.pdev` invalid.

## Test/Build Signals
Compilation catches declaration drift. Runtime probe/remove on legacy platforms validates setup and cleanup.
