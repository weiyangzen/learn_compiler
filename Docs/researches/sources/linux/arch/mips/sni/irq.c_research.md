# Research: sources/linux/arch/mips/sni/irq.c

## Purpose
Implements low-level interrupt setup and dispatch for the platform described by `sources/linux/arch/mips/sni/irq.c`, including mask/unmask policy and routing into generic Linux IRQ handlers.

## Important APIs/Data Structures
- function `plat_irq_dispatch()` calling `sni_hwint`
- function `sni_isa_irq_handler()` calling `i8259_irq, unlikely, generic_handle_irq`
- function `arch_init_irq()` calling `init_i8259_irqs, sni_a20r_irq_init, sni_pcit_irq_init`

## Control Flow
- Top-level execution visible in this file follows the function order: `plat_irq_dispatch()` -> `sni_hwint`; `sni_isa_irq_handler()` -> `i8259_irq, unlikely, generic_handle_irq`; `arch_init_irq()` -> `init_i8259_irqs, sni_a20r_irq_init, sni_pcit_irq_init, sni_pcit_cplus_irq_init`.
- Interrupt dispatch terminates in `plat_irq_dispatch`, so masking, pending-bit decoding, and CPU IRQ routing in this file are on the hot path for every delivered platform interrupt.

## Dependencies
- Included headers: `linux/delay.h`, `linux/init.h`, `linux/interrupt.h`, `linux/irq.h`, `linux/kernel.h`, `asm/i8259.h`, `asm/io.h`, `asm/sni.h`, `asm/irq.h`, `asm/irq_cpu.h`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
