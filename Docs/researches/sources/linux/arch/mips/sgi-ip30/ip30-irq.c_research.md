# Research: sources/linux/arch/mips/sgi-ip30/ip30-irq.c

## Purpose
Provides machine-specific support code for the sgi-ip30 platform. The implementation is organized around entry points like `heart_alloc_int`, `ip30_error_irq`, `ip30_normal_irq`, `ip30_ack_heart_irq`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `heart_alloc_int`, `ip30_error_irq`, `ip30_normal_irq`, `ip30_ack_heart_irq`, `ip30_mask_heart_irq`, `ip30_mask_and_ack_heart_irq`, `ip30_unmask_heart_irq`, `ip30_set_heart_irq_affinity`. important local structures include `heart_irq_data`, `irq_chip`.

## Control Flow
Generic MIPS hook functions present here include `arch_init_irq`. At runtime the hot path usually starts in the controller setup code, then moves into mask/unmask helpers and finally into the interrupt dispatch handlers that decode pending bits and call generic IRQ code.

## Dependencies
Direct dependencies include `linux/errno.h`, `linux/init.h`, `linux/interrupt.h`, `linux/irq.h`, `linux/irqdomain.h`, `linux/percpu.h`, `linux/spinlock.h`, `linux/tick.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `arch_init_irq`.

## Risks
IRQ code is bit- and register-sensitive; a wrong mask, polarity, or dispatch decision usually causes hangs, spurious interrupts, or lost device events.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/errno.h`, `linux/init.h`, `linux/interrupt.h`, `linux/irq.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
