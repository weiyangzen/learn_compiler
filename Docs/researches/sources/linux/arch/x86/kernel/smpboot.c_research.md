# Research: sources/linux/arch/x86/kernel/smpboot.c

## Purpose
Implements x86 secondary CPU bring-up, topology construction, scheduling-domain shaping, and CPU hotplug teardown/play-dead behavior. This is the largest architecture-side SMP lifecycle file.

## Important APIs and Data Structures
- `start_secondary()` is the AP entry function after trampoline handoff.
- `native_kick_ap()`, `do_boot_cpu()`, and `wakeup_secondary_cpu_via_init()` drive AP startup.
- `set_cpu_sibling_map()` and the `match_*()` helpers build SMT/core/die/cache sibling masks.
- `native_smp_prepare_cpus()`, `native_smp_prepare_boot_cpu()`, and `native_smp_cpus_done()` bracket system-wide SMP initialization.
- Hotplug helpers include `cpu_disable_common()`, `native_cpu_disable()`, `native_play_dead()`, and `mwait_play_dead()`.

## Control Flow
Boot begins by allocating per-CPU topology masks and preparing platform state. For each AP, `native_kick_ap()` validates the APIC ID, captures MTRR state, initializes the idle task and irq stacks, and calls `do_boot_cpu()`. That routine selects the trampoline, configures warm-reset vectors when required, and invokes APIC-specific or INIT/SIPI wakeup methods. On the AP side, `start_secondary()` performs minimal early CPU state setup, optional microcode loading, cpuhotplug alive synchronization, CPU/FPU initialization, sibling-map setup, TSC sync, delay calibration, and finally enters `cpu_startup_entry()`. Separately, topology helpers derive SMT, LLC, L2 cluster, die, and package relationships for scheduler domains. Hot-unplug paths tear a CPU out of those masks, offline LAPIC/IRQs, and park the CPU in MWAIT, cpuidle, or HLT loops.

## Dependencies
This file depends on APIC and real-mode trampoline code, cpuhotplug synchronization, topology and NUMA helpers, TSC synchronization, microcode loading, cache/AP bringup, tboot shutdown hooks, MTRR state, scheduler-domain APIs, and cpuidle.

## Integration Points
It is the architecture implementation behind generic CPU bring-up and hotplug. Scheduler topology, SMT policy, NMI selftests, tboot, SEV SNP wakeups, and parallel bringup all connect through this file.

## Risks
The code has strict ordering constraints between entry-stack setup, microcode, cpuhotplug state, APIC enablement, and interrupt enabling. Startup timing, INIT/SIPI delays, and topology heuristics are highly platform-dependent. Hotplug teardown is also delicate because interrupts and FPU/debug state must not leak across an offline/online cycle.

## Test/Build Signals
Signals include successful multi-core boot, correct CPU topology exposure, scheduler-domain shape, CPU hotplug online/offline cycles, and stable reboot/kexec behavior. Build/runtime variation depends heavily on `CONFIG_SMP`, `CONFIG_NUMA`, `CONFIG_HOTPLUG_CPU`, `CONFIG_X86_64`, and platform APIC features.
