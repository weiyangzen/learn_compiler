# Research: sources/linux/arch/arm/mach-pxa/irqs.h

## Purpose
- Interrupt number map for the PXA machine layer. It gives symbolic names to on-chip IRQ lines and exposes the common IRQ-init prototype.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa_mask_irq`, `pxa_unmask_irq`, `icip_handle_irq`, `ichp_handle_irq`, `pxa_init_irq`, `PXA_ISA_IRQ`, `PXA_IRQ`, `IRQ_SSP3`, `IRQ_MSL`, `IRQ_USBH2`.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- External dependencies are mostly Linux core headers for `asm/irq.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
