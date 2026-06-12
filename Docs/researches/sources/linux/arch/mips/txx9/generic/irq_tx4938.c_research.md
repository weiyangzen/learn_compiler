# Research: sources/linux/arch/mips/txx9/generic/irq_tx4938.c

## Purpose
Implements low-level interrupt setup and dispatch for the platform described by `sources/linux/arch/mips/txx9/generic/irq_tx4938.c`, including mask/unmask policy and routing into generic Linux IRQ handlers.

## Important APIs/Data Structures
- function `tx4938_irq_init()` calling `mips_cpu_irq_init, txx9_irq_init, irq_set_chained_handler`

## Control Flow
- Top-level execution visible in this file follows the function order: `tx4938_irq_init()` -> `mips_cpu_irq_init, txx9_irq_init, irq_set_chained_handler, txx9_irq_set_pri`.

## Dependencies
- Included headers: `linux/init.h`, `linux/interrupt.h`, `linux/irq.h`, `asm/irq_cpu.h`, `asm/txx9/tx4938.h`.
- Subsystem dependencies are visible through calls such as `irq_set_chained_handler`.

## Integration Points
- Hooks a parent IRQ into a chained controller path.

## Risks
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
