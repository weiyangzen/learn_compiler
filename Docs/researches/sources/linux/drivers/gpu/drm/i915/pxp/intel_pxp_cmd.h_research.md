# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.h

## Purpose
Declares the GPU command helper used to terminate PXP sessions.

## Important APIs/data structures
Forward declares `struct intel_pxp` and exposes `intel_pxp_terminate_session(struct intel_pxp *pxp, u32 idx)`.

## Control flow
No executable control flow is present. Callers invoke the function as part of session teardown.

## Dependencies
Includes Linux types for `u32`.

## Integration points
Used by `intel_pxp_session.c` to terminate the arb session in hardware.

## Risks
The contract assumes `pxp->ce` was initialized by the main PXP init path. Calling it without an enabled PXP context is handled in the implementation but indicates lifecycle misuse.

## Test/build signals
Compile checks validate the prototype across session and command modules. Runtime errors come from the implementation return value.
