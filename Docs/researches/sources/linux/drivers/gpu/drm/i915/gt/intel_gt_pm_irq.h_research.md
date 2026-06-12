# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.h

## Purpose
This header declares helpers for GT PM interrupt mask, enable, disable, and IIR reset operations.

## Important APIs/data structures
It declares `gen6_gt_pm_unmask_irq`, `gen6_gt_pm_mask_irq`, `gen6_gt_pm_enable_irq`, `gen6_gt_pm_disable_irq`, and `gen6_gt_pm_reset_iir`.

## Control flow
No executable flow exists in the header.

## Dependencies
It includes Linux types and forward-declares `struct intel_gt`.

## Integration points
RPS and GT interrupt code include this header to manage PM interrupt state.

## Risks
The function names are Gen6-prefixed but cover later platforms too; callers must rely on implementation version dispatch rather than bypassing it.

## Test/build signals
Compile coverage validates declarations against implementation and callers.
