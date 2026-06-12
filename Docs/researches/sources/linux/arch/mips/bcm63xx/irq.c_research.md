# Research: sources/linux/arch/mips/bcm63xx/irq.c

## Purpose
Implements BCM63xx interrupt dispatch, internal/external IRQ masking, and interrupt-controller setup for cascaded and non-cascaded external IRQ modes.

## Important APIs/Data Structures
- Key functions: `get_ext_irq_perf_reg()`, `handle_internal()`, `plat_irq_dispatch()`, `bcm63xx_internal_irq_mask()`, `bcm63xx_internal_irq_unmask()`, `bcm63xx_external_irq_mask()`, `bcm63xx_external_irq_unmask()`, `bcm63xx_external_irq_clear()`, `bcm63xx_init_irq()`, `arch_init_irq()`
- Data structures/types: `struct irq_data`, `struct cpumask`, `struct irq_chip`
- Notable macros/constants: `BUILD_IPIC_INTERNAL`

## Control Flow
`plat_irq_dispatch()` loops over CP0 pending bits and routes timer, software, internal, and external interrupts to `do_IRQ()` or `dispatch_internal()`. Generated helpers from `BUILD_IPIC_INTERNAL()` scan internal pending bits fairly, while external IRQ callbacks program the PERF external interrupt control registers. `arch_init_irq()` and `bcm63xx_init_irq()` install the chip operations and register layout.

## Dependencies
- Headers: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/interrupt.h>`, `<linux/irq.h>`, `<linux/spinlock.h>`, `<asm/irq_cpu.h>`, `<asm/mipsregs.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_regs.h>`, `<bcm63xx_io.h>`, `<bcm63xx_irq.h>`
- Representative call dependencies: `handle_internal()` -> `do_IRQ()`; `plat_irq_dispatch()` -> `read_c0_cause()`, `read_c0_status()`, `do_IRQ()`, `dispatch_internal()`; `bcm63xx_internal_irq_mask()` -> `internal_irq_mask()`

## Integration Points
Consumes SoC IRQ numbering from `cpu.c` and provides the standard MIPS IRQ hooks used by the kernel core.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
