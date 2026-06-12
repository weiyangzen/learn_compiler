# Research: sources/linux/arch/arm/kernel/smp.c

## Purpose
This file is the core ARM SMP implementation. It manages secondary CPU bring-up, CPU hotplug teardown, IPI setup/handling, per-CPU topology/cache info capture, cpufreq-based delay recalibration, and backtrace-stop support.

## Important APIs/data structures
- Boot/orchestration: `smp_set_ops()`, `__cpu_up()`, `secondary_start_kernel()`, `smp_prepare_cpus()`, `smp_cpus_done()`.
- Hotplug: `__cpu_disable()`, `arch_cpuhp_cleanup_dead_cpu()`, `arch_cpu_idle_dead()`.
- IPI logic: `set_smp_ipi_range()`, `handle_IPI()`, `ipi_handler()`, `smp_send_stop()`, `arch_smp_send_reschedule()`, `arch_send_call_function_*()`.
- Support helpers: `smp_store_cpu_info()`, `register_ipi_completion()`, `arch_trigger_cpumask_backtrace()`.
- Data structures: `struct secondary_data`, `enum ipi_msg_type`, `struct smp_operations smp_ops`, per-CPU completion and loops-per-jiffy reference state.

## Control flow
`__cpu_up()` prepares any big.LITTLE per-CPU processor tables, fills `secondary_data` with the idle task stack, page table pointers, and task pointer, then asks platform `smp_ops.smp_boot_secondary()` to start the target CPU. It waits for `cpu_running` completion and reports timeout or boot failure.

Secondaries enter `secondary_start_kernel()`, switch away from idmap MM, flush predictors/TLBs, attach to `init_mm`, re-run CPU init, invoke platform secondary init, set up IPIs, calibrate delay, store CPU info/topology, mark themselves online, and enter the idle loop.

IPI setup allocates percpu IRQs for a small fixed message space and dispatches wakeup, timer, reschedule, call-function, stop, irq-work, completion, and backtrace events. Hotplug teardown offlines the CPU, migrates IRQs, flushes cache/TLB state, and then relies on platform kill/die hooks to remove power or clocks.

## Dependencies
- Generic SMP, IRQ, cpuhotplug, cpufreq, irq_work, and tracepoint infrastructure.
- ARM MMU/cache/TLB/idmap/topology helpers.
- Platform `struct smp_operations` chosen by `setup.c`.

## Integration points
- Central consumer of platform SMP backends such as PSCI.
- Supplies generic kernel SMP entry points and IPI transport for ARM.
- Updates topology and bug/cache state in tandem with `topology.c`, `setup.c`, and `smp_tlb.c`.

## Risks
- Secondary bring-up depends on correctly populated `secondary_data`, proper cache synchronization, and platform firmware/hardware behavior.
- IPI numbering is constrained by SGI availability and secure firmware reservations.
- Hotplug return path in `arch_cpu_idle_dead()` is intentionally unusual and must preserve stack/register assumptions.

## Test/build signals
- Config gates include `CONFIG_HOTPLUG_CPU`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST`, `CONFIG_IRQ_WORK`, `CONFIG_CPU_FREQ`, `CONFIG_BIG_LITTLE`, and `CONFIG_HARDEN_BRANCH_PREDICTOR`.
- Strong runtime signals are successful CPU online/offline transitions, visible `SMP: Total of ... processors activated`, working IPIs, and absence of `failed to come online`/`unable to kill` messages.
