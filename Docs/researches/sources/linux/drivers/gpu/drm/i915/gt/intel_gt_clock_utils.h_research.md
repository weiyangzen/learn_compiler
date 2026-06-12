# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.h

## Purpose
This header exposes GT clock initialization, optional debug validation, and interval conversion helpers.

## Important APIs/data structures
It declares `intel_gt_init_clock_frequency`, `intel_gt_check_clock_frequency`, `intel_gt_clock_interval_to_ns`, `intel_gt_pm_interval_to_ns`, `intel_gt_ns_to_clock_interval`, and `intel_gt_ns_to_pm_interval`.

## Control flow
No runtime flow is defined except the debug configuration branch: when `CONFIG_DRM_I915_DEBUG_GEM` is disabled, `intel_gt_check_clock_frequency()` compiles to an empty inline.

## Dependencies
It includes Linux integer types and forward-declares `struct intel_gt`.

## Integration points
The header is used by GT init, PM, and debugfs code that needs frequency setup or conversions without depending on implementation details.

## Risks
Callers must ensure `intel_gt_init_clock_frequency()` ran before conversion helpers are used.

## Test/build signals
Build coverage catches mismatch with implementation and debug configuration. Runtime signals are indirect through PM timing and frequency reporting.
