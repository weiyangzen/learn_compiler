# Research: sources/linux/drivers/irqchip/irq-pic32-evic.c

## Purpose
This file implements the Microchip PIC32MZDA EVIC interrupt controller, including priority setup, edge/level flow selection, and MIPS external interrupt dispatch.

## Important APIs/data structures
- `struct evic_chip_data` caches per-hwirq trigger types and a list of external interrupts with configurable polarity.
- `plat_irq_dispatch()` reads `REG_INTSTAT` and dispatches through `do_domain_IRQ()` on MIPS builds.
- `pic32_irq_domain_map()` maps generic chips, selects alternate chip types based on DT trigger type, clears flags, and assigns default priority.
- `pic32_irq_domain_xlate()` stores trigger sense during DT translation.

## Control flow
Initialization maps EVIC registers, allocates per-bank private data, creates a linear domain sized from `NR_IRQS`, allocates two generic chip types per bank, and configures level and edge operations. Mapping an IRQ clears its enable and flag bits, applies a default priority, and switches to the edge chip when DT provided an edge trigger. External IRQ polarity is read from `microchip,external-irqs` and programmed only for those hwirqs.

## Dependencies
The driver depends on Linux generic IRQ chips, OF address parsing, PIC32 register set/clear helpers from platform data, MIPS IRQ dispatch hooks when built for MIPS, and `NR_IRQS`.

## Integration points
The controller is declared for `microchip,pic32mzda-evic` and becomes the default IRQ domain. Board code can use the exported weak `board_bind_eic_interrupt` hook to bind EVIC vectors to register sets.

## Risks
All interrupts must be described through DT for early trigger-type selection to work as intended. External interrupts support rising or falling edge only, not both. The private allocation uses one `evic_chip_data` per generic chip bank, while `irq_types` is indexed by global hwirq, so future `NR_IRQS` changes require care.

## Test/build signals
Build coverage needs PIC32/MIPS or compatible platform support and generic irq chips. Runtime signals are successful default-domain registration, correct vector dispatch from `REG_INTSTAT`, initialized priorities, and polarity changes for listed external IRQs.
