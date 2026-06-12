# Research: sources/linux/arch/mips/rb532/irq.c

## Purpose
Implements platform interrupt masking, affinity, dispatch, and controller initialization. The implementation is organized around entry points like `irq_to_group`, `group_to_ip`, `enable_local_irq`, `disable_local_irq`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `irq_to_group`, `group_to_ip`, `enable_local_irq`, `disable_local_irq`, `ack_local_irq`, `rb532_enable_irq`, `rb532_disable_irq`, `rb532_mask_and_ack_irq`. important local structures include `intr_group`, `irq_chip`. notable register or flag macros include `RC32434_NR_IRQS`, `READ_PEND`, `READ_MASK`, `WRITE_MASK`.

## Control Flow
Generic MIPS hook functions present here include `arch_init_irq`, `plat_irq_dispatch`. At runtime the hot path usually starts in the controller setup code, then moves into mask/unmask helpers and finally into the interrupt dispatch handlers that decode pending bits and call generic IRQ code.

## Dependencies
Direct dependencies include `linux/bitops.h`, `linux/errno.h`, `linux/init.h`, `linux/io.h`, `linux/kernel_stat.h`, `linux/signal.h`, `linux/sched.h`, `linux/types.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `arch_init_irq`, `plat_irq_dispatch`.

## Risks
IRQ code is bit- and register-sensitive; a wrong mask, polarity, or dispatch decision usually causes hangs, spurious interrupts, or lost device events.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/bitops.h`, `linux/errno.h`, `linux/init.h`, `linux/io.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
