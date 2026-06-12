# Research: sources/linux/drivers/gpu/drm/i915/i915_selftest.h

## Purpose
`i915_selftest.h` centralizes compile-time and runtime hooks for i915 mock, live, and performance selftests. It lets production builds compile out selftest-only code while preserving stubs and declarations.

## Important APIs/data structures
The main structure is `struct i915_selftest`, carrying timeout, random seed, filter, and mock/live/perf selection fields. When `CONFIG_DRM_I915_SELFTEST` is enabled, the header declares `i915_mock_selftests()`, `i915_live_selftests()`, `i915_perf_selftests()`, generated selftest function prototypes from selftest include lists, `struct i915_subtest`, setup/teardown helpers, `__i915_subtests()`, `i915_subtests()`, `i915_live_subtests()`, `intel_gt_live_subtests()`, `SUBTEST()`, and timeout/hexdump utilities.

## Control flow
Enabled builds route test arrays through setup, per-subtest execution, and teardown helpers. Disabled builds return success from top-level selftest entry points and compile selftest declarations away through macros.

## Dependencies
It depends on Linux types and optionally fault injection. It forward-declares PCI, i915, and GT types and includes selftest manifest headers when enabled.

## Integration points
Many files in this subset include selftest C files under `CONFIG_DRM_I915_SELFTEST`, using this header to gate declarations and selftest-only exports.

## Risks
Selftest-only macros can hide code from normal builds, so both enabled and disabled configurations matter. Live tests interact with real hardware and force GuC scheduler disable delay to zero in helper macros.

## Test/build signals
Builds with and without `CONFIG_DRM_I915_SELFTEST` are important. Runtime signals are mock/live/perf selftest pass/fail results, timeout reports, and hexdump diagnostics.
