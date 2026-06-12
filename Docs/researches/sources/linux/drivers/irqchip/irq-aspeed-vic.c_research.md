# Research: sources/linux/drivers/irqchip/irq-aspeed-vic.c

## Purpose
This file implements the Aspeed VIC interrupt controller for AST2400/AST2500, including root IRQ handling, child IRQ mapping, and controller hardware initialization.

## Important APIs/data structures
Driver state is `struct aspeed_vic`, with global `system_avic`. Important routines include `vic_init_hw()`, `avic_handle_irq()`, `avic_ack_irq()`, `avic_mask_irq()`, `avic_unmask_irq()`, `avic_mask_ack_irq()`, `avic_map()`, and `avic_of_init()`. `avic_chip` and `avic_dom_ops` provide irq_chip and domain behavior.

## Control flow
OF init maps the VIC register block, initializes hardware masks/triggers, creates a linear domain for 64 IRQs, sets the global IRQ handler, and stores controller state. The root handler reads pending IRQ status, finds active bits, and dispatches mapped child IRQs. Mask, unmask, acknowledge, and mask-ack operations program VIC enable and edge-clear registers.

## Dependencies
The driver depends on OF address/IRQ helpers, irqdomains, IRQ chip APIs, MMIO, syscore/device headers, ARM exception/IRQ handling, and Linux list/slab infrastructure.

## Integration points
`IRQCHIP_DECLARE()` entries bind `aspeed,ast2400-vic` and `aspeed,ast2500-vic`. It acts as the platform root interrupt controller through `set_handle_irq()` and exposes child IRQs through its domain.

## Risks
As a root controller, incorrect initialization can prevent nearly all platform interrupts. Edge clear, mask, and trigger registers must be programmed in the right order. The global singleton assumes one system VIC.

## Test/build signals
Built for Aspeed platforms. Runtime signals include boot-time VIC init, root IRQ dispatch, per-source mask/unmask/ack behavior, and working peripheral interrupts on AST2400/AST2500 systems.
