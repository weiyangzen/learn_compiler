# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_irq.c

## Purpose
Handles and controls PXP/KCR interrupt delivery for termination, firmware-requested app termination, and reset completion events.

## Important APIs/data structures
Exports `intel_pxp_irq_handler()`, `intel_pxp_irq_enable()`, and `intel_pxp_irq_disable()`. Uses `pxp->session_events`, `pxp->irq_enabled`, GT IRQ lock, KCR interrupt enable/mask registers, and session work.

## Control flow
The handler runs under `gt->irq_lock`, marks termination in progress for termination bits, queues invalidation and termination request events, records reset-complete events, and schedules `session_work`. Enable resets pending KCR IIR once, unmasks PXP interrupts, and marks enabled. Disable masks interrupts, synchronizes IRQs, resets IIR, and flushes session work.

## Dependencies
Depends on GT IRQ helpers, uncore register writes, i915 IRQ synchronization, PXP session/core helpers, and runtime PM declarations.

## Integration points
PXP hardware init/fini calls enable/disable. Debugfs termination simulation calls the handler with a synthetic interrupt vector.

## Risks
Handler requires the IRQ lock. Disabling while PXP is still active triggers a warning because re-enable requires global termination. Workqueue ordering is central to completing termination.

## Test/build signals
Runtime signals include queued session events, IRQ synchronization, and WARNs for disabled/active mismatch or invalid handler use.
