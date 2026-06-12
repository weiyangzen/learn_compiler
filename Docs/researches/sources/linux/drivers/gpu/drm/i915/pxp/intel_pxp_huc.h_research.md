# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_huc.h

## Purpose
Declares the HuC load/auth helper that routes HuC authentication through PXP.

## Important APIs/data structures
Forward declares `struct intel_pxp` and exposes `intel_pxp_huc_load_and_auth()`.

## Control flow
No executable control flow. The implementation performs the TEE stream command flow.

## Dependencies
No heavy includes; depends on the PXP type declaration.

## Integration points
Included by `intel_pxp_tee.c` for HuC authentication after component bind.

## Risks
Callers must ensure the PXP component and HuC firmware object are available before invoking the helper.

## Test/build signals
Compile-time prototype checking is the header signal; runtime status comes from `intel_pxp_huc.c`.
