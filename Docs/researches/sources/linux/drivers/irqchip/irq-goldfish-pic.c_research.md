# Research: sources/linux/drivers/irqchip/irq-goldfish-pic.c

## Purpose
This file implements the MIPS Goldfish Programmable Interrupt Controller as a cascaded 32-line interrupt controller. It maps pending bits from a parent IRQ into a legacy IRQ domain.

## Important APIs/Data Structures
`struct goldfish_pic_data` stores the MMIO base and irqdomain. The driver uses a generic irqchip configured with enable and disable registers, plus `goldfish_irq_domain_ops` with one-cell translation.

## Control Flow
Probe allocates controller state, maps the parent IRQ and MMIO base, masks all PIC interrupts, allocates a generic chip for 32 lines starting at `GFPIC_IRQ_BASE`, creates a legacy irqdomain, and installs `goldfish_pic_cascade()` as the chained parent handler. The cascade handler reads pending bits, handles the highest set hwirq repeatedly, and clears handled bits from the local pending variable.

## Dependencies
The file depends on OF address/IRQ parsing, chained IRQ helpers, generic irqchip helpers, and memory-mapped Goldfish PIC registers.

## Integration Points
`IRQCHIP_DECLARE(google_gf_pic, "google,goldfish-pic", ...)` connects it to device tree. Downstream devices use the domain's one-cell interrupt specifier. The controller is subordinate to a single parent interrupt line.

## Risks
The domain is legacy and hardcodes Linux IRQ base 8, matching the emulator/platform expectation. Pending bits are not explicitly acknowledged here beyond generic chip mask/unmask behavior, so hardware semantics must match level-style pending handling. Initialization errors carefully unwind, but no remove path exists because it is an early irqchip.

## Test/Build Signals
Build signals are MIPS/OF irqchip compilation with generic irqchip support. Runtime signals include the "Successfully registered" message, correct handling of all 32 child lines, and no parent IRQ mapping or MMIO mapping errors.
