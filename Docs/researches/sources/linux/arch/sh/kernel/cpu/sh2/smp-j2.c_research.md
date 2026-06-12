# Research: sources/linux/arch/sh/kernel/cpu/sh2/smp-j2.c

## Purpose
Provides J2-specific SMP operations including CPU startup, IPI delivery, and per-CPU identification via device-tree described MMIO blocks.

## Important APIs/Data Structures
- Function `j2_ipi_interrupt_handler()`.
- Function `j2_smp_setup()`.
- Function `j2_start_cpu()`.
- Function `j2_smp_processor_id()`.
- Function `j2_send_ipi()`.
- Key local object `struct device_node *np;`.
- Key local object `struct device_node *np;`.
- Key local object `static struct plat_smp_ops j2_smp_ops = {`.

## Control Flow
The SMP setup path discovers MMIO blocks from the device tree, requests the per-CPU IPI interrupt, constrains unavailable CPUs, releases secondaries by writing entry and release addresses, and delivers IPIs by setting software message bits plus a hardware trigger bit.

## Dependencies
- Includes <linux/smp.h>
- Includes <linux/interrupt.h>
- Includes <linux/io.h>
- Includes <linux/of_address.h>
- Includes <linux/of_irq.h>
- Includes <asm/cmpxchg.h>

## Integration Points
- Integrated from the SH architecture boot, trap, or device-registration path.

## Risks
This code operates close to SH hardware and boot sequencing, so incorrect register values or ordering bugs tend to fail early and non-locally.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
