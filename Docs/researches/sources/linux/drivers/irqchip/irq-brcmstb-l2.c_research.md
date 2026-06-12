# Research: sources/linux/drivers/irqchip/irq-brcmstb-l2.c

## Purpose
This file implements the generic Broadcom STB Level 2 interrupt controller. It supports both latched edge controllers and level controllers through a shared probe routine with different register offset descriptions.

## Important APIs/Data Structures
`struct brcmstb_intc_init_params` describes flow handler and status/clear/mask register offsets. `struct brcmstb_l2_intc_data` stores the domain, generic chip, status and mask offsets, wake state, and saved mask for PM.

## Control Flow
Probe maps registers, masks all child interrupts, optionally clears latched status, maps the parent IRQ, creates a 32-line generic-chip domain, installs the chained handler, and configures ack/mask/unmask/PM callbacks. The chained handler reads status masked by inverse mask status, dispatches all pending bits, and uses a write memory barrier before returning to the parent.

## Dependencies
It depends on OF platform irqchip registration, generic IRQ chips, chained IRQ helpers, and PM callbacks through generic chip operations.

## Integration Points
It binds edge-style compatibles `brcm,l2-intc`, `brcm,hif-spi-l2-intc`, `brcm,upg-aux-aon-l2-intc` and level-style `brcm,bcm7271-l2-intc`. `brcm,irq-can-wake` enables parent wake and child wake mask support.

## Risks
The level variant has no clear register, so ack behavior differs from edge controllers. A zero pending status from the parent path is treated as bad/spurious. Wake-capable cold boot intentionally preserves latched wake interrupts.

## Test/Build Signals
Runtime signals include the "registered L2 intc" message, successful parent IRQ mapping, no bad IRQ reports during normal operation, edge status clearing on latched controllers, and mask restoration after suspend/resume.
