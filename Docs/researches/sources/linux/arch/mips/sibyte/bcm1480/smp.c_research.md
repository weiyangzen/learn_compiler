# Research: sources/linux/arch/mips/sibyte/bcm1480/smp.c

## Purpose
Provides machine-specific support code for the sibyte platform. The implementation is organized around entry points like `bcm1480_smp_init`, `bcm1480_send_ipi_single`, `bcm1480_send_ipi_mask`, `bcm1480_init_secondary`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `bcm1480_smp_init`, `bcm1480_send_ipi_single`, `bcm1480_send_ipi_mask`, `bcm1480_init_secondary`, `bcm1480_smp_finish`, `bcm1480_boot_secondary`, `bcm1480_smp_setup`, `bcm1480_prepare_cpus`.

## Control Flow
The file first discovers CPUs or node topology, then installs IPI or mailbox plumbing, and finally participates in secondary CPU bring-up and per-CPU initialization.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/delay.h`, `linux/smp.h`, `linux/kernel_stat.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `asm/mmu_context.h`, `asm/io.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
SMP bring-up races or bad IPI routing tend to fail very early and can leave secondary CPUs wedged without much diagnostic output.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/delay.h`, `linux/smp.h`, `linux/kernel_stat.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
