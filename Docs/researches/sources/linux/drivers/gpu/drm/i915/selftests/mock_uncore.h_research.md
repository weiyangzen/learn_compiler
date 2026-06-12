# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_uncore.h

## Purpose
This header declares the mock uncore initializer used by i915 selftests.

## Important APIs/data structures
It forward-declares `drm_i915_private` and `intel_uncore`, then exposes `mock_uncore_init(struct intel_uncore *uncore, struct drm_i915_private *i915)`.

## Control flow
Mock-device setup passes the embedded uncore and owning i915 pointer into the initializer before tests execute code paths that call uncore MMIO helpers.

## Dependencies
The header itself has no includes; consumers provide the concrete type definitions.

## Integration points
It is part of the mock GEM device fixture and supports GT/GEM tests that require a populated uncore object.

## Risks
The header does not communicate that the implementation returns zero for all reads. Callers needing register simulation need additional test scaffolding.

## Test/build signals
Compilation validates the declaration, while runtime signal is absence of null function-pointer failures in mock uncore access.
