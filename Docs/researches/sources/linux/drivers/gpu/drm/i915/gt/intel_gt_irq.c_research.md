# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_irq.c

## Purpose
This file implements GT interrupt handling, reset, and postinstall programming for Gen5/6, Gen8, and Gen11+ interrupt models.

## Important APIs/data structures
Public APIs include `gen11_gt_irq_handler`, `gen11_gt_reset_one_iir`, `gen11_gt_irq_reset`, `gen11_gt_irq_postinstall`, `gen5_gt_irq_handler`, `gen6_gt_irq_handler`, `gen8_gt_irq_handler`, `gen8_gt_irq_reset`, `gen8_gt_irq_postinstall`, `gen5_gt_irq_reset`, `gen5_gt_irq_postinstall`, and Gen5 GT IRQ mask helpers. It uses `gt->irq_lock`, `gt->gt_imr`, `gt->pm_ier`, `gt->pm_imr`, engine class/instance tables, and GT interrupt registers from `intel_gt_regs.h`.

## Control flow
Gen11 handling locks `irq_lock`, checks interrupt banks from master control, reads DW bits, selects identity registers, clears valid identity state, routes engine interrupts by class/instance, and handles OTHER-class GuC/RPS/PXP/GSC/GSC proxy interrupts. Gen8 reads GT IIR banks for render/copy/video/PM/GuC and clears them. Gen5/6 routes legacy user interrupts and parity errors. Reset paths disable enables and mask all relevant banks; postinstall paths program enable and mask registers based on engines, CCS, GuC, and GSC presence.

## Dependencies
It depends on listed GT headers plus i915 IRQ/register helpers, breadcrumbs, RPS, PXP IRQ, and GSC proxy hooks.

## Integration points
Top-level device interrupt code calls these handlers by platform generation. Engine request completion, GuC host events, RPS events, PXP, GSC, and media GT routing all integrate here.

## Risks
Interrupt identity selection must happen under `irq_lock` and must clear shared/DW state in the documented order. Standalone media GT routing in `pick_gt()` is sensitive to class/instance encodings. Incorrect masks can lose user interrupts or leave storming sources enabled.

## Test/build signals
Build coverage catches register/API drift. Runtime signals include working request completion interrupts, GuC events, RPS events, no unknown interrupt warnings, and successful suspend/resume IRQ reset/postinstall.
