# Research: sources/linux/include/linux/irqchip/irq-omap-intc.h

## Purpose
This header declares OMAP interrupt controller idle, suspend, and context-management hooks.

## Important APIs and Data Structures
APIs include `omap_irq_pending()`, `omap_intc_save_context()`, `omap_intc_restore_context()`, `omap3_intc_suspend()`, `omap3_intc_prepare_idle()`, and `omap3_intc_resume_idle()`.

## Control Flow
OMAP platform power-management code queries pending interrupts, saves controller context before low-power states, prepares the INTC for idle, and restores/resumes it afterward.

## Dependencies
The header has no includes beyond its guard and relies on implementation-side OMAP INTC state.

## Integration Points
It integrates the TI OMAP INTC driver with SoC idle and suspend/resume paths.

## Risks
Context save/restore ordering is critical for wakeup and interrupt delivery after idle. Misreporting pending IRQs can either block idle or enter idle with work pending.

## Test/Build Signals
Tests should cover suspend/resume, idle entry/exit, pending interrupt detection, and wake interrupt delivery on OMAP3-class systems.
