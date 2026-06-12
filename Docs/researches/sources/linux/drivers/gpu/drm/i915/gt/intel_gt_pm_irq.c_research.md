# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.c

## Purpose
This file updates GT PM interrupt enable/mask state for Gen6+ PM/RPS events across legacy, Gen8, and Gen11 register layouts.

## Important APIs/data structures
Exports are `gen6_gt_pm_unmask_irq`, `gen6_gt_pm_mask_irq`, `gen6_gt_pm_enable_irq`, `gen6_gt_pm_disable_irq`, and `gen6_gt_pm_reset_iir`. It uses `gt->pm_ier`, `gt->pm_imr`, `gt->irq_lock`, and PM interrupt registers from `intel_gt_regs.h`.

## Control flow
Mask writes choose `GEN11_GPM_WGBOXPERF_INTR_MASK`, `GEN8_GT_IMR(2)`, or `GEN6_PMIMR` by graphics version; Gen11 shifts PM bits into the upper word. Enable writes choose the matching IER register. Update helpers modify cached IMR/IER state under `irq_lock`, write hardware only when the IMR changes, and reset IIR by writing the reset mask twice followed by a posting read.

## Dependencies
It depends on `intel_gt.h`, `intel_gt_irq.h`, `intel_gt_pm_irq.h`, `intel_gt_regs.h`, and i915 register helpers.

## Integration points
RPS/PM code calls these helpers while holding the GT IRQ lock to enable, disable, mask, unmask, or clear PM interrupt sources.

## Risks
All exported helpers require `gt->irq_lock` held where asserted. Wrong version selection or missing Gen11 shift would mask the wrong interrupt bits. Cached IMR/IER must stay synchronized with hardware.

## Test/build signals
Build coverage catches register and prototype drift. Runtime signals include working RPS interrupts, no PM interrupt storms, and lockdep-clean calls.
