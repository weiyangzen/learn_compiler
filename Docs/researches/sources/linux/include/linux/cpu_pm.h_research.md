# Research: sources/linux/include/linux/cpu_pm.h

## Purpose
This header defines CPU power-management notifier events used when CPUs or CPU clusters enter and exit low-power states that may reset per-CPU or shared hardware context.

## Important APIs/data structures
`enum cpu_pm_event` defines CPU and cluster enter, enter-failed, and exit events. The public API exports notifier registration plus `cpu_pm_enter()`, `cpu_pm_exit()`, `cpu_cluster_pm_enter()`, and `cpu_cluster_pm_exit()` when `CONFIG_CPU_PM` is enabled.

## Control flow
Low-level idle, suspend, or hotplug code calls enter notifiers before powering down CPU-local or cluster domains, calls enter-failed on aborts, and calls exit notifiers after power is restored. CPU notifications must run on the affected CPU, while cluster notifications run after all CPUs in the domain have been handled.

## Dependencies
It includes kernel and notifier headers. The notifier ABI uses standard `struct notifier_block` callbacks and passes event values as `unsigned long`.

## Integration points
The header integrates platform idle code, suspend paths, CPU hotplug, interrupt controllers, timers, caches, floating-point units, and any driver needing save/restore notification around CPU power loss.

## Risks
All notifications must be called with interrupts disabled. Misordered CPU and cluster notifications can lose device context or restore global state too early. Disabled builds return success from stubs, so callers must not assume notification work occurred.

## Test/build signals
Builds with `CONFIG_CPU_PM` exercise real notifier registration and event dispatch. Runtime validation should cover idle-state entry/exit, failed entry paths, suspend/resume, and hotplug interactions with interrupt and timer drivers.
