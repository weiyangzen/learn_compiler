# Research: sources/linux/arch/mips/sibyte/sb1250/smp.c

## Purpose
Provides C implementation logic for `sources/linux/arch/mips/sibyte/sb1250/smp.c`, centered on `sb1250_smp_init` and the other file-local entry points that connect architecture code to Linux subsystems.

## Important APIs/Data Structures
- function `sb1250_smp_init()` calling `change_c0_status`
- function `sb1250_send_ipi_single()` calling `__raw_writeq`
- function `sb1250_send_ipi_mask()` calling `for_each_cpu, sb1250_send_ipi_single`
- function `sb1250_init_secondary()` calling `sb1250_smp_init`
- function `sb1250_smp_finish()` calling `sb1250_clockevent_init, local_irq_enable`
- function `sb1250_boot_secondary()` calling `cfe_cpu_start, cpu_logical_map, __KSTK_TOS`
- function `sb1250_smp_setup()` calling `init_cpu_possible, cpumask_of, cfe_cpu_stop`
- function `sb1250_prepare_cpus()`

## Control Flow
- Top-level execution visible in this file follows the function order: `sb1250_smp_init()` -> `change_c0_status`; `sb1250_send_ipi_single()` -> `__raw_writeq`; `sb1250_send_ipi_mask()` -> `for_each_cpu, sb1250_send_ipi_single`; `sb1250_init_secondary()` -> `sb1250_smp_init`; `sb1250_smp_finish()` -> `sb1250_clockevent_init, local_irq_enable`; `sb1250_boot_secondary()` -> `cfe_cpu_start, cpu_logical_map, __KSTK_TOS, task_thread_info`; `sb1250_smp_setup()` -> `init_cpu_possible, cpumask_of, cfe_cpu_stop, set_cpu_possible`.

## Dependencies
- Included headers: `linux/init.h`, `linux/delay.h`, `linux/interrupt.h`, `linux/smp.h`, `linux/kernel_stat.h`, `linux/sched/task_stack.h`, `asm/mmu_context.h`, `asm/io.h`, `asm/fw/cfe/cfe_api.h`, `asm/sibyte/sb1250.h`.
- Subsystem dependencies are visible through calls such as `__raw_writeq`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
