# Research: sources/linux/arch/sh/kernel/cpu/sh4a/smp-shx3.c

## Purpose
Platform SMP operations for SH-X3. It maps logical and physical CPUs, requests per-CPU IPI interrupts, programs reset and standby registers for secondary cores, and publishes the plat_smp_ops table consumed by generic SH SMP code.

## Important APIs/Data Structures
- Key functions: `ipi_interrupt_handler()`, `shx3_smp_setup()`, `shx3_prepare_cpus()`, `shx3_start_cpu()`, `shx3_smp_processor_id()`, `shx3_send_ipi()`, `shx3_update_boot_vector()`, `shx3_cpu_prepare()`

## Control Flow
shx3_smp_setup() seeds cpu_possible_map and boot-CPU low-power bits, then assigns logical IDs. shx3_prepare_cpus() allocates IPI handlers and marks CPUs present. __cpu_up() in generic code later calls shx3_start_cpu(), which writes reset vectors and toggles STBCR bits until the target core boots. The late_initcall installs a CPU hotplug prepare callback that rewrites the boot vector before an offline/online cycle.

## Dependencies
- Included headers indicate dependencies on `linux/init.h`, `linux/kernel.h`, `linux/cpumask.h`, `linux/smp.h`, `linux/interrupt.h`, `linux/io.h`, `linux/sched.h`, `linux/delay.h`, `linux/cpu.h`, `asm/sections.h`.
- Lifecycle hooks are wired through initcalls: `register_shx3_cpu_notifier`.

## Integration Points
Hands messages to the common SMP layer via smp_message_recv(), collaborates with generic SH hotplug callbacks through native_cpu_die/native_cpu_disable/native_play_dead, and plugs into CPU hotplug state management with cpuhp_setup_state_nocalls().

## Risks
This code directly twiddles SoC reset and sleep registers and assumes at most four CPUs via BUG_ON(cpu >= 4). Wrong register programming can hang a secondary core permanently or leave it in reset. IPI irq numbers are also fixed offsets, so mismatches break cross-CPU coordination immediately.

## Test/Build Signals
- Build signals include the late_initcall and successful linkage of shx3_smp_ops. Runtime signals are secondary CPU discovery, successful request_irq() for IPI lines, CPU online transitions, and functioning reschedule/call-function IPIs on SH-X3 SMP hardware.
- Observed initcall hooks in the source: `register_shx3_cpu_notifier`.
