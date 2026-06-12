# Research: sources/linux/arch/mips/sgi-ip30/ip30-smp.c

## Purpose
Implements IP30 SMP operations, IPI delivery, and secondary CPU startup glue. The implementation is organized around entry points like `ip30_smp_send_ipi_single`, `ip30_smp_send_ipi_mask`, `ip30_smp_setup`, `ip30_smp_prepare_cpus`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `ip30_smp_send_ipi_single`, `ip30_smp_send_ipi_mask`, `ip30_smp_setup`, `ip30_smp_prepare_cpus`, `ip30_smp_boot_secondary`, `ip30_smp_init_cpu`, `ip30_smp_finish`. important local structures include `mpconf`, `plat_smp_ops`. notable register or flag macros include `MPCONF_MAGIC`, `MPCONF_ADDR`, `MPCONF_SIZE`, `MPCONF`, `MP_NCPU`.

## Control Flow
The file first discovers CPUs or node topology, then installs IPI or mailbox plumbing, and finally participates in secondary CPU bring-up and per-CPU initialization.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `asm/time.h`, `asm/sgi/heart.h`, `ip30-common.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
SMP bring-up races or bad IPI routing tend to fail very early and can leave secondary CPUs wedged without much diagnostic output.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `asm/time.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
