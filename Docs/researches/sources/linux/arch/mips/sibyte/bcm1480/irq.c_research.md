# Research: sources/linux/arch/mips/sibyte/bcm1480/irq.c

## Purpose
Implements platform interrupt masking, affinity, dispatch, and controller initialization. The implementation is organized around entry points like `bcm1480_mask_irq`, `bcm1480_unmask_irq`, `bcm1480_set_affinity`, `disable_bcm1480_irq`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `bcm1480_mask_irq`, `bcm1480_unmask_irq`, `bcm1480_set_affinity`, `disable_bcm1480_irq`, `enable_bcm1480_irq`, `ack_bcm1480_irq`, `init_bcm1480_irqs`, `arch_init_irq`. important local structures include `irq_chip`. notable register or flag macros include `IMR_IP2_VAL`, `IMR_IP3_VAL`, `IMR_IP4_VAL`, `IMR_IP5_VAL`, `IMR_IP6_VAL`.

## Control Flow
Generic MIPS hook functions present here include `arch_init_irq`, `plat_irq_dispatch`. At runtime the hot path usually starts in the controller setup code, then moves into mask/unmask helpers and finally into the interrupt dispatch handlers that decode pending bits and call generic IRQ code.

## Dependencies
Direct dependencies include `linux/kernel.h`, `linux/init.h`, `linux/linkage.h`, `linux/interrupt.h`, `linux/smp.h`, `linux/spinlock.h`, `linux/mm.h`, `linux/kernel_stat.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `arch_init_irq`, `plat_irq_dispatch`.

## Risks
IRQ code is bit- and register-sensitive; a wrong mask, polarity, or dispatch decision usually causes hangs, spurious interrupts, or lost device events.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/kernel.h`, `linux/init.h`, `linux/linkage.h`, `linux/interrupt.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
