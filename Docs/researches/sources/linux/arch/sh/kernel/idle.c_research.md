# Research: sources/linux/arch/sh/kernel/idle.c

## Purpose
Provides the SH idle loop selection and CPU-offline sleep path.

## Important APIs/Data Structures
- Key functions: `default_idle()`, `arch_cpu_idle_dead()`, `arch_cpu_idle()`, `select_idle_routine()`, `stop_this_cpu()`

## Control Flow
select_idle_routine() chooses the platform-specific idle callback if one exists or falls back to default_idle(), which enables interrupts, executes cpu_sleep(), and disables interrupts again on return. arch_cpu_idle() simply calls the selected routine, while arch_cpu_idle_dead() and stop_this_cpu() are the terminal paths used when a CPU is being taken offline.

## Dependencies
- Included headers indicate dependencies on `linux/cpu.h`, `linux/module.h`, `linux/init.h`, `linux/mm.h`, `linux/pm.h`, `linux/tick.h`, `linux/preempt.h`, `linux/thread_info.h`, `linux/irqflags.h`, `linux/smp.h`.

## Integration Points
Used by generic idle and hotplug code, and indirectly by reboot/halt paths through stop_this_cpu(). It depends on platform code optionally overriding the sh_idle function pointer before final setup.

## Risks
Idle code seems simple but runs continuously on every CPU. Interrupt enable/disable ordering and online-map transitions in stop_this_cpu() must remain exact or hotplug and restart flows can hang.

## Test/Build Signals
- Build signal is straightforward linkage with processor and SMP helpers. Runtime signals are stable idle behavior, successful hotplug offline loops, and correct halt/reboot stop-this-CPU handling.
