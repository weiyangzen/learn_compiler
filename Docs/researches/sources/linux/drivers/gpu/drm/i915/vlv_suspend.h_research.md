# Research: sources/linux/drivers/gpu/drm/i915/vlv_suspend.h

## Purpose
This header declares the Valleyview/Cherryview suspend/resume support hooks used by i915 power-management code.

## Important APIs/data structures
It forward-declares `struct drm_i915_private` and exposes `vlv_suspend_init()`, `vlv_suspend_cleanup()`, `vlv_suspend_complete()`, and `vlv_resume_prepare()`.

## Control flow
Driver setup calls init, suspend paths call complete after the device is ready for low-power entry, resume paths call prepare before normal operation resumes, and driver teardown calls cleanup.

## Dependencies
The header includes Linux types for `bool` and integer/error declarations.

## Integration points
It bridges generic i915 PM sequencing with VLV/CHV-specific Gunit save/restore logic.

## Risks
Callers must use these only in the correct platform and PM phase order. Cleanup without prior init is tolerated by the implementation.

## Test/build signals
Compilation validates PM callers. Runtime signal is stable suspend/resume on affected platforms and clean no-op behavior on other platforms.
