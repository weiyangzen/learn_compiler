# Research: sources/linux/arch/powerpc/platforms/52xx/mpc52xx_pic.c

## Purpose
This file implements the MPC52xx interrupt controller driver. It maps the controller into Linux irq domains, provides separate irq chips for external, main, peripheral, and SDMA sources, and decodes the encoded-status register to return pending interrupts.

## Important APIs/Data Structures
Global mappings `intr`, `sdma`, and `mpc52xx_irqhost` hold controller state. Distinct `irq_chip` instances model external IRQs, main IRQs, peripheral IRQs, and SDMA/bestcomm IRQs. Public machine hooks are `mpc52xx_init_irq()` and `mpc52xx_get_irq()`.

## Control Flow
`mpc52xx_init_irq()` maps PIC and SDMA blocks, masks/clears all interrupts, preserves external IRQ configuration, zeroes priorities, creates the irq domain, and sets it as default. DT IRQ translation combines level-1 and level-2 fields into a hardware IRQ number, while `mpc52xx_irqhost_map()` selects the correct chip and handler. `mpc52xx_get_irq()` reads the encoded status register, prefers critical then main then peripheral sources, and special-cases SDMA task interrupts into a separate virq range.

## Dependencies
Depends on OF matching, irq-domain APIs, big-endian MMIO helpers, and MPC52xx PIC/SDMA register definitions.

## Integration Points
All MPC52xx board files use this PIC layer unless they explicitly stack another cascaded controller on top, as `media5200.c` does.

## Risks
Critical interrupts are largely unsupported except external IRQ0, so unexpected critical sources are nopped with warnings. Correct DT encoding is essential because the driver assumes a specific three-cell interrupt format.

## Test/Build Signals
Build signals are the exported machine hooks and irq-domain registration. Runtime indicators include the `MPC52xx PIC is up and running!` message, debug logs for mappings, and warnings when unsupported critical IRQs appear.
