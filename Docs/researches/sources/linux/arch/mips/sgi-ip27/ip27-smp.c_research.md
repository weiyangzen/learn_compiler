# Research: sources/linux/arch/mips/sgi-ip27/ip27-smp.c

## Purpose
Implements IP27 SMP discovery, IPI delivery, and secondary CPU boot orchestration. The implementation is organized around entry points like `node_scan_cpus`, `cpu_node_probe`, `intr_clear_all`, `ip27_send_ipi_single`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `node_scan_cpus`, `cpu_node_probe`, `intr_clear_all`, `ip27_send_ipi_single`, `ip27_send_ipi_mask`, `ip27_init_cpu`, `ip27_smp_finish`, `ip27_boot_secondary`.

## Control Flow
The file first discovers CPUs or node topology, then installs IPI or mailbox plumbing, and finally participates in secondary CPU bring-up and per-CPU initialization.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `linux/topology.h`, `linux/nodemask.h`, `asm/page.h`, `asm/processor.h`, `asm/ptrace.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
SMP bring-up races or bad IPI routing tend to fail very early and can leave secondary CPUs wedged without much diagnostic output.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `linux/topology.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
