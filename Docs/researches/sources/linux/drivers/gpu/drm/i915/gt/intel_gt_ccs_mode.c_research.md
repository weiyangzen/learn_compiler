# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_ccs_mode.c

## Purpose
This file computes the fixed CCS slice load-balancing mode value for DG2 platforms.

## Important APIs/data structures
The single exported function is `intel_gt_apply_ccs_mode(struct intel_gt *gt)`. It uses `gt->ccs.cslices`, `CCS_MASK(gt)`, `I915_MAX_CCS`, and the `XEHP_CCS_MODE_CSLICE()` register-field macro.

## Control flow
Non-DG2 platforms return zero. DG2 platforms find the first available CCS engine, iterate all possible CCS slices, route available compute slices to that first CCS engine, and mark unavailable slices with `XEHP_CCS_MODE_CSLICE_MASK`.

## Dependencies
It includes `i915_drv.h`, `intel_gt.h`, `intel_gt_ccs_mode.h`, and `intel_gt_regs.h`.

## Integration points
The computed mode is meant to be written by GT setup/workaround code that programs `XEHP_CCS_MODE`/CCS load balancing. It depends on GT engine discovery having populated `gt->ccs.cslices` and the CCS engine mask.

## Risks
`__ffs(CCS_MASK(gt))` assumes at least one CCS engine exists when DG2 reaches this path. Incorrect `cslices` or engine mask state can route slices to fused-off engines or mark usable slices unavailable.

## Test/build signals
Build coverage validates register macros. Runtime signals are correct compute engine availability on DG2 and absence of CCS dispatch failures after programming the returned value.
