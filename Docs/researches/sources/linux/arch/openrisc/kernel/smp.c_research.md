# Research: sources/linux/arch/openrisc/kernel/smp.c

## Purpose
Main OpenRISC SMP implementation: secondary CPU boot, IPI handling, cross-call wiring, and remote TLB flush support.

## Important APIs/Data Structures
- functions: `or1k_ipi_enable`, `boot_secondary`, `smp_init_cpus`, `smp_prepare_cpus`, `smp_cpus_done`, `__cpu_up`, `secondary_start_kernel`, `handle_IPI`
- declarations: `void`, `DEFINE_SPINLOCK`, `DECLARE_COMPLETION`, `EXPORT_SYMBOL`
- data structures/types: `struct cpumask`, `struct thread_info`, `enum ipi_msg_type`, `struct task_struct`, `struct device_node`, `struct mm_struct`, `struct flush_tlb_data`, `struct vm_area_struct`

## Control Flow
Boot-time code discovers CPUs and starts secondaries, after which runtime flow is driven by incoming IPIs that are decoded into reschedule, call-function, stop, and TLB-shootdown actions.

## Dependencies
- Direct includes: `linux/smp.h`, `linux/cpu.h`, `linux/interrupt.h`, `linux/sched.h`, `linux/sched/mm.h`, `linux/irq.h`, `linux/of.h`, `asm/cpuinfo.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `or1k_ipi_enable`, `boot_secondary`, `smp_init_cpus`, `smp_prepare_cpus`, `smp_cpus_done`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
SMP code mixes boot ordering, interrupts, and MM interactions. Races here tend to produce rare hangs, stale TLB state, or cross-CPU corruption.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements. Multi-core boot, IPI traffic, and remote TLB invalidation are the important runtime signals.
