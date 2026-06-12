# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_engine.c

## Purpose
Small dispatcher for live engine selftests. It currently routes i915 engine live testing to the engine PM selftest suite.

## Important APIs/Data Structures
- `intel_engine_live_selftests(struct drm_i915_private *i915)`: entry point called by the broader i915 selftest harness.
- `tests[]`: NULL-terminated array of functions taking `struct intel_gt *`, currently containing `live_engine_pm_selftests`.

## Control Flow
The entry point obtains the primary GT through `to_gt(i915)`, walks the function pointer array, and returns immediately on the first nonzero error. If all suites pass, it returns zero.

## Dependencies
- `i915_selftest.h` for selftest context and device types.
- `selftest_engine.h` for the engine PM suite declaration.
- The GT is resolved from the i915 private device.

## Integration Points
- Bridges the global i915 live selftest registry to GT-scoped engine tests.
- Adding another engine suite here changes live selftest coverage and ordering.

## Risks
- The ordered array is simple but easy to extend incorrectly; a missing NULL terminator would overrun.
- Early-return behavior means later suites are skipped after the first failure.

## Test/Build Signals
- Build failures show prototype mismatch between suite declarations and the dispatcher array.
- Runtime signal is the first failing engine suite error returned to the outer selftest harness.
