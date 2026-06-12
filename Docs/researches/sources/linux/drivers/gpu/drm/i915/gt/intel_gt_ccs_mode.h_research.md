# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_ccs_mode.h

## Purpose
This header declares the CCS mode helper used to compute the DG2 fixed CCS load-balancing register value.

## Important APIs/data structures
It forward-declares `struct intel_gt` and declares `unsigned int intel_gt_apply_ccs_mode(struct intel_gt *gt)`.

## Control flow
No executable flow is present. Callers include this header when they need the computed mode value from the implementation file.

## Dependencies
The header is intentionally minimal and does not include GT type definitions.

## Integration points
It connects CCS programming code with the DG2-specific calculation in `intel_gt_ccs_mode.c`.

## Risks
The API returns a raw register value, so callers must know which register and platform conditions apply.

## Test/build signals
Compile coverage verifies declaration/definition consistency and catches missing include usage in CCS programming paths.
