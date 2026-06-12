# Research: sources/linux/arch/riscv/kernel/smp.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/smp.c`. SMP initialisation and IPI support Based on arch/arm64/kernel/smp.c

## Important APIs/Data Structures
Top-level routines include `smp_setup_processor_id`, `riscv_hartid_to_cpuid`, `ipi_stop`, `ipi_cpu_crash_stop`, `ipi_cpu_crash_stop`, `send_ipi_mask`, `send_ipi_single`, `arch_irq_work_raise`. Important type declarations include `enum ipi_message_type {`. Exported symbols include `__cpuid_to_hartid_map`, `arch_smp_send_reschedule`.

## Control Flow
Top-level flow is organized around `smp_setup_processor_id`, `riscv_hartid_to_cpuid`, `ipi_stop`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result.

## Dependencies
Primary headers: `<linux/cpu.h>`, `<linux/clockchips.h>`, `<linux/interrupt.h>`, `<linux/module.h>`, `<linux/kexec.h>`, `<linux/kgdb.h>`, `<linux/percpu.h>`, `<linux/profile.h>`, `<linux/smp.h>`, `<linux/sched.h>`, ....

## Integration Points
Exports symbols for wider kernel use: `__cpuid_to_hartid_map`, `arch_smp_send_reschedule`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
