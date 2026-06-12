# Research: sources/linux/kernel/cpu_pm.c

## Purpose
This file provides the CPU power-management notifier chain used by low-level idle and suspend paths to inform drivers that a CPU or CPU cluster is entering or leaving a low-power state. The notifications let local CPU resources, interrupt controllers, timers, and coprocessor state save/restore around power-domain loss.

## Important APIs and Data Structures
- `cpu_pm_notifier` wraps a `raw_notifier_head` and a `raw_spinlock_t`, chosen because idle-task notification paths must not block, including on PREEMPT_RT.
- `cpu_pm_register_notifier()` and `cpu_pm_unregister_notifier()` add/remove notifier blocks.
- `cpu_pm_enter()` / `cpu_pm_exit()` notify per-CPU low-power transitions.
- `cpu_cluster_pm_enter()` / `cpu_cluster_pm_exit()` notify cluster-level power transitions.
- Under `CONFIG_PM`, `cpu_pm_syscore_ops` wires these notifications into syscore suspend/resume.

## Control Flow
Registration and unregistration acquire the raw spinlock with IRQ saving before touching the notifier chain. Entry notifications use `raw_notifier_call_chain_robust()` so an entry failure triggers the paired failed/down event (`CPU_PM_ENTER_FAILED` or `CPU_CLUSTER_PM_ENTER_FAILED`) for callbacks already invoked. Exit notifications call the normal raw notifier chain under RCU read lock.

When syscore suspend runs, `cpu_pm_suspend()` calls CPU entry first and cluster entry second. Resume reverses the order with cluster exit then CPU exit.

## Dependencies
The implementation depends on raw notifier chains, raw spinlocks, RCU read-side sections, syscore suspend/resume registration, and CPU PM event definitions from `linux/cpu_pm.h`.

## Integration Points
Platform idle, CPU suspend, and architecture-specific low-power code call the exported enter/exit functions with interrupts disabled. Drivers that need CPU-local or cluster-local state preservation register notifier blocks. The syscore integration gives whole-system PM users a generic default notification path when `CONFIG_PM` is enabled.

## Risks
Notifier callbacks run in contexts that cannot sleep and often with interrupts disabled. A blocking callback, an unbalanced enter/exit sequence, or incorrect failure handling can leave CPU-local state unrestored. The cluster APIs require all CPUs in the domain to have entered CPU PM before cluster enter and no CPU to exit before cluster exit, so platform sequencing must be exact.

## Test and Build Signals
Build coverage depends on `CONFIG_PM` for syscore integration. Runtime signals are platform suspend/idle tests, callback failure injection if available, lockdep/RT sleeping warnings, and device drivers confirming paired enter/failed/exit notifications around low-power transitions.
