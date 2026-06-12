# Research: sources/linux/arch/mips/bmips/irq.c

## Purpose
Supplies BMIPS IRQ initialization and compare-interrupt selection logic.

## Important APIs/Data Structures
- Key functions: `get_c0_compare_int()`, `arch_init_irq()`
- Data structures/types: `struct of_device_id`, `struct device_node`

## Control Flow
`get_c0_compare_int()` determines which interrupt line carries the compare timer, and `arch_init_irq()` wires that into generic MIPS CPU IRQ initialization.

## Dependencies
- Headers: `<linux/of.h>`, `<linux/irqchip.h>`, `<asm/bmips.h>`, `<asm/irq.h>`, `<asm/irq_cpu.h>`, `<asm/time.h>`
- Representative call dependencies: `arch_init_irq()` -> `of_find_matching_node()`, `of_node_put()`, `irqchip_init()`

## Integration Points
Provides BMIPS-specific behavior to the common MIPS interrupt core.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
