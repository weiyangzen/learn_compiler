# Research: sources/linux/arch/sh/kernel/cpu/irq/imask.c

## Purpose
Implements an interrupt controller shim that masks and unmasks IRQs by manipulating the SH SR.IMASK priority field.

## Important APIs/Data Structures
- Function `set_interrupt_registers()`.
- Function `mask_imask_irq()`.
- Function `unmask_imask_irq()`.
- Function `make_imask_irq()`.
- Key local object `static struct irq_chip imask_irq_chip = {`.

## Control Flow
Masking clears a bit in the software bitmap and may raise the effective interrupt threshold; unmasking sets the bit, recomputes the first masked priority level, and writes the new threshold into SR through inline assembly.

## Dependencies
- Includes <linux/ptrace.h>
- Includes <linux/errno.h>
- Includes <linux/kernel_stat.h>
- Includes <linux/signal.h>
- Includes <linux/sched.h>
- Includes <linux/interrupt.h>
- Includes <linux/init.h>
- Includes <linux/bitops.h>

## Integration Points
- Integrated from the SH architecture boot, trap, or device-registration path.

## Risks
The software bitmap must stay consistent with SR.IMASK updates. A bug here can permanently mask interrupts or allow supposedly blocked levels through.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
