# Research: sources/linux/drivers/irqchip/irq-wpcm450-aic.c

## Purpose
This file implements the Nuvoton WPCM450 Advanced Interrupt Controller as a root interrupt controller with 32 sources.

## Important APIs/Data Structures
`struct wpcm450_aic` stores the MMIO base and irq domain. `wpcm450_aic_chip` supplies fasteoi, mask, unmask, and type callbacks. AIC registers include source control, mask enable/disable commands, priority encoding, interrupt source number, and end-of-service.

## Control Flow
OF init rejects parent controllers, allocates global state, maps registers, initializes hardware, sets the root IRQ handler, and creates a 32-entry domain. Hardware init masks all interrupts, reads IPER and writes EOSCR to clear service state, then programs all sources as high-level priority 7. The handler reads IPER to determine the source and dispatches it; EOI writes EOSCR.

## Dependencies
The driver depends on OF MMIO mapping, ARM exception IRQ handling, irqdomain linear mapping, and direct MMIO access.

## Integration Points
Compatible string is `nuvoton,wpcm450-aic`. It is intended to be a root controller only, not cascaded behind another irqchip.

## Risks
Although hardware supports multiple trigger types, the driver only accepts level-high because other modes are untested. The global `aic` pointer means one instance. Domain creation is not checked for failure after `irq_domain_create_linear()`.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation includes boot as root handler, level-high source delivery, mask/unmask commands, and end-of-service behavior.
