# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_gtt.h

## Purpose
This header declares mock GTT helpers for i915 selftests.

## Important APIs/data structures
It forward-declares `drm_i915_private`, `i915_ggtt`, and `intel_gt`. Public functions are `mock_init_ggtt()`, `mock_fini_ggtt()`, and `mock_ppgtt()`.

## Control flow
The expected sequence is GGTT initialization during mock GT/device setup, optional PPGTT creation for test-local address spaces, and GGTT finalization during device teardown.

## Dependencies
The header has no includes and leaves type definitions to consumers.

## Integration points
`mock_gem_device.c` uses this contract to install fake global address-space support. Other selftests can call `mock_ppgtt()` to exercise per-process VM paths.

## Risks
The declarations hide that the implementation is not hardware-backed. Tests requiring real GTT side effects should not treat these helpers as validation of hardware page-table programming.

## Test/build signals
Build signal is successful inclusion in mock-device users. Runtime signal is correct mock VM lifetime and no address-space finalization warnings.
