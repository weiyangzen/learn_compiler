# Research: sources/linux/arch/loongarch/kernel/irq.c

## Purpose
Implements LoongArch interrupt controller setup, vector/irq domain initialization, per-CPU interrupt accounting, and IPI statistics exposure.

## Important APIs/Data Structures
Key types: `acpi_vector_group`, `seq_file`, `acpi_table_header`, `acpi_table_mcfg`, `acpi_mcfg_allocation`, `page`. Key entry points: `DEFINE_PER_CPU`, `DEFINE_PER_CPU_SHARED_ALIGNED`, `EXPORT_PER_CPU_SYMBOL`, `atomic_inc`, `show_ipi_list`, `seq_printf`, `acpi_table_parse`, `irq_set_nr_irqs`, `MAX`, `clear_csr_ecfg`.

## Control Flow
Main functions in this unit include `DEFINE_PER_CPU`, `DEFINE_PER_CPU_SHARED_ALIGNED`, `EXPORT_PER_CPU_SYMBOL`, `atomic_inc`, `show_ipi_list`, `seq_printf`, `acpi_table_parse`, `irq_set_nr_irqs`, `MAX`, `clear_csr_ecfg`. Initialization parses interrupt-controller related firmware data, sizes the IRQ space, sets CSR masks, initializes irqchip state, and registers procfs/per-CPU accounting helpers for runtime visibility. Compile/runtime behavior is partitioned by configuration symbols such as `CONFIG_SMP`.

## Dependencies
Direct dependencies visible in this file include `linux/kernel.h`, `linux/acpi.h`, `linux/atomic.h`, `linux/delay.h`, `linux/init.h`, `linux/interrupt.h`, `linux/irqchip.h`, `linux/kernel_stat.h`, `linux/proc_fs.h`, `linux/minmax.h`. Important configuration gates are `CONFIG_SMP`.

## Integration Points
It integrates firmware-discovered platform data into later generic subsystems such as memblock, irqchip, topology, serial/console, sysfb, and NUMA handling.

## Risks
Firmware-provided tables are only as trustworthy as the platform, so parser assumptions and fallback behavior must tolerate malformed or partial inputs. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_SMP`.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
