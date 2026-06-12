# Research: sources/linux/drivers/irqchip/irq-aspeed-scu-ic.c

## Purpose
This file implements Aspeed SCU interrupt-controller variants that expose SCU status bits as cascaded child IRQs, supporting both combined and split enable/status register layouts.

## Important APIs/data structures
Important structures are `struct aspeed_scu_ic_variant` and `struct aspeed_scu_ic`. Variant entries are created with `SCU_VARIANT()`. Important routines include `aspeed_scu_ic_irq_handler_combined()`, `aspeed_scu_ic_irq_handler_split()`, combined/split mask and unmask helpers, `aspeed_scu_ic_irq_set_affinity()`, `aspeed_scu_ic_map()`, `aspeed_scu_ic_of_init_common()`, `aspeed_scu_ic_find_variant()`, and `aspeed_scu_ic_of_init()`.

## Control flow
DT init matches the compatible string to a variant, maps SCU registers, creates a linear irqdomain, configures the correct irq_chip and handler for combined or split ISR/IER layouts, and chains to the parent IRQ. Runtime handlers read pending SCU bits, shift/mask them according to variant metadata, and dispatch child IRQs. Mask/unmask either updates a combined enable field or split enable register.

## Dependencies
The file depends on bit operations, MMIO, IRQ domains, chained IRQ helpers, OF address/IRQ parsing, and core IRQ APIs.

## Integration points
It declares compatibles for AST2400, AST2500, AST2600 SCU interrupt controllers, and AST2700 SCU IC instances. Child consumers receive interrupts through the created irqdomain.

## Risks
Variant metadata controls bit shift, enable mask, IRQ count, and register offsets; wrong metadata misroutes or drops interrupts. Combined-register updates can affect unrelated SCU bits if masks are wrong. Split vs combined handler selection is critical.

## Test/build signals
Built for Aspeed platforms. Runtime validation includes matching each compatible, correct number of child IRQs, functional mask/unmask, and interrupt dispatch from each SCU status source.
