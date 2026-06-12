# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_flush_test.h

## Purpose
Declares the common i915 live-test flush helper.

## Important APIs/Data Structures
- Forward declaration of `struct drm_i915_private`.
- `int igt_flush_test(struct drm_i915_private *i915)`.

## Control Flow
No runtime flow is present in the header. Callers invoke the implementation after GPU work or in teardown paths.

## Dependencies
Implementation depends on GT idle/wedging APIs; the header intentionally keeps dependencies minimal.

## Integration Points
Included by selftest harness and live/perf test files that need a standard idle check.

## Risks
Changing the signature affects many live selftests. Because the implementation may wedge the GT, callers should treat nonzero return as a serious teardown failure.

## Test/Build Signals
Compile errors catch signature drift. Runtime signals are emitted by `igt_flush_test.c`.
