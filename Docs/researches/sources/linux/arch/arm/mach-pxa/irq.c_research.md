# Research: sources/linux/arch/arm/mach-pxa/irq.c

## Purpose
- PXA internal interrupt-controller implementation. It maps the legacy IRQ registers into Linux irqdomain state, installs the low-level IRQ entry handlers, and preserves controller state across suspend.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa_mask_irq`, `pxa_unmask_irq`, `pxa_irq_map`, `pxa_init_irq_common`, `pxa_irq_suspend`, `pxa_irq_resume`, `pxa_internal_irq_chip`, `pxa_irq_ops`, `pxa_irq_syscore_ops`, `pxa_irq_syscore`.

## Control Flow
- Runtime behavior is centered on `irq_base()`, `pxa_mask_irq()`, `pxa_unmask_irq()`, `icip_handle_irq()`, `ichp_handle_irq()`, `pxa_irq_map()`.

## Dependencies
- Local dependencies visible in this file are `irqs.h`, `generic.h`, `pxa-regs.h`.
- External dependencies are mostly Linux core headers for `linux/bitops.h`, `linux/init.h`, `linux/module.h`, `linux/interrupt.h`, `linux/syscore_ops.h`, `linux/io.h`, `linux/irq.h`, `linux/of_address.h`.

## Integration Points
- Suspend/resume integration uses syscore hooks, which means this code runs outside normal device-driver ordering and must preserve hardware state itself.

## Risks
- The file is tightly coupled to fixed MMIO addresses and register bit layouts. Any silicon variant mismatch or stale register definition can fail very early and usually without graceful recovery.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
