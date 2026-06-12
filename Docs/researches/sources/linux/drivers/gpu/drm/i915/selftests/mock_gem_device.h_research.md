# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_gem_device.h

## Purpose
This header declares the mock GEM device lifecycle used by i915 selftests.

## Important APIs/data structures
It forward-declares `struct drm_i915_private` and exposes `mock_gem_device()`, `mock_device_flush()`, and `mock_destroy_device()`.

## Control flow
Tests call `mock_gem_device()` to obtain a fake `drm_i915_private`, optionally flush outstanding mock work, and finally call `mock_destroy_device()` to release the device.

## Dependencies
The header has no includes and relies on consumers already having any needed i915 types beyond the forward declaration.

## Integration points
It is a central fixture boundary between individual GEM/GT selftests and the larger mock setup implemented in `mock_gem_device.c`.

## Risks
The API is pointer-based and does not encode ownership beyond convention. Tests must destroy only devices returned by this factory and must not use the pointer after destruction.

## Test/build signals
Compilation validates the declarations. Runtime signals come from selftests that successfully allocate, use, flush, and destroy the mock device.
