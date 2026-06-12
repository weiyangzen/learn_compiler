# Research: sources/linux/arch/arm/mach-shmobile/platsmp-scu.c

## Purpose
This file implements the shared SCU-based SMP support layer for several Renesas SoCs. It enables the SCU on the boot CPU, registers a CPU hotplug prepare hook that installs per-CPU reset vectors, and provides common CPU-die and CPU-kill helpers for SCU-managed platforms.

## Important APIs/Data Structures
Key state is `shmobile_scu_base_phys` and `shmobile_scu_base`. Important functions are `shmobile_smp_scu_prepare_cpus()`, `shmobile_smp_scu_cpu_die()`, and `shmobile_smp_scu_cpu_kill()`, with `shmobile_scu_cpu_prepare()` acting as the CPUHP callback that installs `shmobile_boot_scu` for a given CPU.

## Control Flow
Preparation stores the SCU physical base, maps it, enables SCU coherency, sets normal power mode, and registers the CPU hotplug prepare callback. Offlining a CPU clears its boot hook, flushes caches, powers off SCU coherency for that CPU, and jumps into the shared `shmobile_smp_sleep()` loop; `cpu_kill()` then polls the SCU Power Status Register until the target core shows the powered-off encoding.

## Dependencies
It depends on ARM SCU support (`scu_enable`, `scu_power_mode`), the shared hook infrastructure in `platsmp.c`, and the assembly boot entry in `headsmp-scu.S`. It also relies on the ARM CPU hotplug state machine to invoke the prepare callback.

## Integration Points
This helper is shared by EMEV2, R8A7779, and SH73A0 SMP implementations in this subset. Those SoC-specific files provide the wakeup mechanism, while `platsmp-scu.c` owns the common coherency and hotplug mechanics.

## Risks
The code assumes SCU power-mode semantics are consistent across all consumers. Any mismatch in the polling interpretation or missing cache flushes during CPU-offline can produce hotplug hangs that are hard to trace.

## Test/Build Signals
Build signals are successful linkage against ARM SCU and CPUHP symbols. Runtime signals include clean secondary bring-up, reliable CPU offline/online, and CPU-kill polling converging instead of timing out.
