# Research: sources/linux/drivers/irqchip/irq-bcm2835.c

## Purpose
`irq-bcm2835.c` implements the Raspberry Pi BCM2835 ARM control interrupt controller and the cascaded BCM2836 armctrl variant. It handles three banks of interrupts plus hardware shortcut bits and FIQ bootloader cleanup.

## Important APIs/Data Structures
- `struct armctrl_ic intc` stores register pointers and the irq domain.
- `armctrl_chip` provides level IRQ mask and unmask.
- `armctrl_xlate()` converts two-cell bank/bit specifiers into packed hwirqs.
- `get_next_armctrl_hwirq()` decodes bank 0, shortcut, and bank pending status.
- `bcm2835_handle_irq()` and `bcm2836_chained_handle_irq()` dispatch pending children.

## Control Flow
`armctrl_of_init()` maps the register block, creates a linear domain large enough for packed bank IDs, creates mappings for valid bank lines, disables any bootloader-enabled sources, clears FIQ enable, and either installs a root IRQ handler or chains under a parent IRQ. Runtime dispatch repeatedly recomputes the next pending hwirq to tolerate handlers that temporarily enable interrupts.

## Dependencies
The driver depends on OF address/IRQ parsing, ARM exception entry, irq domains, and chained IRQ support.

## Integration Points
Compatible strings `brcm,bcm2835-armctrl-ic` and `brcm,bcm2836-armctrl-ic` select root versus chained operation. Child DT interrupts use two cells: bank and bit.

## Risks
Shortcut interrupts have non-obvious mask and pending semantics. Bank 0 exposes only eight normal bits. The code panics on failed early setup, appropriate for a root interrupt controller but harsh for bring-up.

## Test/Build Signals
Runtime signals include no firmware bug messages for enabled IRQs or FIQ, successful child mappings for GPIO/timer devices, and interrupt delivery through both shortcut and bank-pending paths.
