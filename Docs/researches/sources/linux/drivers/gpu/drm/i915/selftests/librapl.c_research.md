# Research: sources/linux/drivers/gpu/drm/i915/selftests/librapl.c

## Purpose
This file is a minimal RAPL energy measurement shim for i915 selftests. In this source snapshot it reports that RAPL is unsupported and returns zero energy, making the interface safe on builds where real RAPL plumbing is absent.

## Important APIs/data structures
`librapl_supported(const struct drm_i915_private *i915)` always returns `false`. `librapl_energy_uJ()` always returns `0`. There are no private data structures.

## Control flow
Callers can check `librapl_supported()` before attempting energy-sensitive measurements. If they still call `librapl_energy_uJ()`, the result is a neutral zero.

## Dependencies
The file includes `i915_drv.h` for the i915 private type and driver context.

## Integration points
Selftests can compile against a stable energy API without requiring model-specific RAPL implementation in this file.

## Risks
Any test that forgets to gate on `librapl_supported()` may silently treat zero energy as a real reading. This implementation is intentionally a stub, so it is not suitable for performance or power validation.

## Test/build signals
The main signal is successful compilation of tests that reference the librapl API. Runtime behavior should show RAPL-dependent tests skipping or using fallback paths.
