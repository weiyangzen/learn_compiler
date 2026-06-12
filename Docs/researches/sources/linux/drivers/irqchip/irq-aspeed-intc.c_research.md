# Research: sources/linux/drivers/irqchip/irq-aspeed-intc.c

## Purpose
This file implements an Aspeed AST2700 interrupt combiner with enable and status registers, presenting individual status bits as child IRQs.

## Important APIs/data structures
The main structure is `struct aspeed_intc_ic`, containing register base, irqdomain, and a lock. Important routines include `aspeed_intc_ic_irq_handler()`, `aspeed_intc_irq_mask()`, `aspeed_intc_irq_unmask()`, `aspeed_intc_ic_map_irq_domain()`, and `aspeed_intc_ic_of_init()`.

## Control flow
OF init maps registers, reads the parent IRQ, creates a linear irqdomain, and attaches a chained handler. The handler reads the status register and dispatches each active bit. Mask and unmask update the enable register under lock. Domain mapping installs the local irq_chip for each child hwirq.

## Dependencies
The file depends on bit operations, IRQ core, chained IRQ helpers, irqdomains, OF address/IRQ parsing, MMIO access, and spinlocks.

## Integration points
`IRQCHIP_DECLARE(ast2700_intc_ic, "aspeed,ast2700-intc-ic", ...)` registers device-tree initialization. Child devices receive IRQs through the linear domain while the parent IRQ supplies the cascade.

## Risks
Enable-register read/modify/write must be locked against concurrent mask/unmask. The driver assumes 32 IRQs per word. Incorrect parent IRQ or register mapping disables the entire child interrupt set.

## Test/build signals
The source is built for Aspeed platforms. Runtime signals include DT probe, child domain creation, mask/unmask behavior visible in the enable register, and dispatch of individual child status bits.
