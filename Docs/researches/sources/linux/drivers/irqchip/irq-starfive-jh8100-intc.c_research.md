# Research: sources/linux/drivers/irqchip/irq-starfive-jh8100-intc.c

## Purpose
This file implements the StarFive JH8100 external interrupt controller, a 32-source cascaded interrupt controller behind one parent IRQ.

## Important APIs/Data Structures
`struct starfive_irq_chip` stores the MMIO base, child irq domain, and raw spinlock. The `intc_dev` irqchip masks/unmasks individual sources by updating `STARFIVE_INTC_SRC0_MASK`. `starfive_intc_domain_ops` maps one-cell hwirqs to level IRQ handlers.

## Control Flow
`starfive_intc_probe()` allocates state, maps registers, gets reset and clock handles, deasserts reset, enables the clock, creates a 32-entry linear domain, and installs a chained handler on the parent IRQ. The chained handler reads `STARFIVE_INTC_SRC0_INT`, dispatches each set bit through the child domain, then pulses the corresponding clear bit.

## Dependencies
The driver depends on OF MMIO/IRQ helpers, reset controller, clock framework, raw spinlocks, chained IRQ handling, and irqdomain linear mapping.

## Integration Points
It is registered through `IRQCHIP_PLATFORM_DRIVER_BEGIN` with compatible `starfive,jh8100-intc`. Consumers use one-cell interrupt specifiers. Parent IRQ, clock, and reset resources must be present in firmware.

## Risks
Mask register updates are read-modify-write protected by a local lock, but clear pulse ordering after child dispatch is hardware-sensitive. Probe does not use devm-managed resources, so error paths must remain correct. Missing clock/reset resources abort initialization.

## Test/Build Signals
Module metadata and IRQCHIP platform driver macros are build signals. Runtime signals include the registration info log, parent IRQ chaining, clock/reset enablement, and correct dispatch/clear behavior for all 32 bits.
