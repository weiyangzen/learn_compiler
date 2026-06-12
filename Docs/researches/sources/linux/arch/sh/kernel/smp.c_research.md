# Research: sources/linux/arch/sh/kernel/smp.c

## Purpose
Generic SH SMP support layered on top of platform-provided plat_smp_ops.

## Important APIs/Data Structures
- Key functions: `register_smp_ops()`, `smp_store_cpu_info()`, `smp_prepare_cpus()`, `smp_prepare_boot_cpu()`, `native_cpu_die()`, `native_cpu_disable()`, `play_dead_common()`, `native_play_dead()`
- Syscall-facing entry points: `start_secondary()`

## Control Flow
register_smp_ops() records the platform backend. Boot CPU prep seeds logical/physical maps and online state, smp_prepare_cpus() delegates platform setup, __cpu_up() fills the shared stack_start block and asks the platform to start a secondary at _stext, and start_secondary() completes the new CPU’s MMU/trap/online initialization before entering the idle loop. Optional hotplug paths offline CPUs, flush caches/TLBs, migrate IRQs, and wait for CPU_DEAD. IPI helpers delegate outbound messages through mp_ops and inbound messages through smp_message_recv().

## Dependencies
- Included headers indicate dependencies on `linux/err.h`, `linux/cache.h`, `linux/cpumask.h`, `linux/delay.h`, `linux/init.h`, `linux/spinlock.h`, `linux/mm.h`, `linux/module.h`, `linux/cpu.h`, `linux/interrupt.h`.

## Integration Points
Sits between common kernel SMP/hotplug logic and SoC-specific implementations such as shx3_smp_ops. It also depends on head_32.S for stack_start/_stext and on irq.c for irq_ctx_exit during CPU death.

## Risks
This is global multi-CPU bring-up code. Synchronization, cache/TLB cleanup, and online-map transitions must line up with the platform backend precisely or secondary CPUs will hang or corrupt shared state.

## Test/Build Signals
- Build signals are successful linkage of mp_ops users with the platform backend. Runtime signals are secondary CPU bring-up, working IPIs, correct hotplug offline/online transitions, and the final BogoMIPS summary from smp_cpus_done().
