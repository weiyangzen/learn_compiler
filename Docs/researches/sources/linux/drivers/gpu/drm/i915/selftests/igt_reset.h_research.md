# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_reset.h

## Purpose
Declares reset coordination helpers for i915 selftests.

## Important APIs/Data Structures
- Forward declaration of `struct intel_gt`.
- Prototypes for global reset lock/unlock and forced reset.

## Control Flow
No executable flow in the header. Callers bracket reset-sensitive sections or request a forced reset through the implementation.

## Dependencies
Implementation depends on i915 GT reset internals; the header only needs Linux types.

## Integration Points
Included by selftests that manipulate or verify reset behavior.

## Risks
Consumers must pair lock/unlock and must tolerate permanent wedge if forced reset fails.

## Test/Build Signals
Compile errors indicate signature drift; runtime signals come from `igt_reset.c` and reset-aware callers.
