# Research: sources/linux/arch/arm/mm/cache-l2x0-pmu.c
## Purpose
This file exposes the L220/PL310 event counters as a Linux `perf` PMU. Because the hardware counters saturate instead of wrapping, the driver uses periodic hrtimer polling rather than interrupts to sample and reset counters.

## Important APIs/Data Structures
- Global PMU state: `l2x0_base`, `l2x0_pmu`, `pmu_cpu`, `events[]`, `l2x0_name`, `l2x0_pmu_hrtimer`.
- Perf callbacks: `l2x0_pmu_event_init`, `add`, `del`, `start`, `stop`, `read`, `pmu_enable`, `pmu_disable`.
- Sysfs support: `struct l2x0_event_attribute`, attribute groups for `events` and `cpumask`.
- Lifecycle hooks: `l2x0_pmu_register`, `l2x0_pmu_init`, `l2x0_pmu_suspend`, `l2x0_pmu_resume`.

## Control Flow
`l2x0_pmu_register()` is called by the main L2X0 driver to stash the base address and identify whether the cache is L220 or PL310. Later, `device_initcall(l2x0_pmu_init)` allocates a `struct pmu`, resets counters, sets a one-second hrtimer poll interval, registers CPU hotplug migration handling, and registers the PMU with perf. Event add/start programs one of two counters, starts polling when the first counter is allocated, and `l2x0_pmu_poll()` periodically disables the PMU, reads each live counter into perf counts, resets them to zero, then reenables counting. Suspend/resume stops and reloads active events around outer-cache power transitions.

## Dependencies
It depends on Linux perf core, hrtimers, CPU hotplug, cpumasks, and L2X0 register definitions from `<asm/hardware/cache-l2x0.h>`. It is also coupled to `cache-l2x0.c`, which supplies the base address and calls suspend/resume helpers.

## Integration Points
This file is built for `CONFIG_CACHE_L2X0_PMU` and activated only if `cache-l2x0.c` identifies a supported L220 or PL310 controller. It integrates with perf user space through PMU registration and sysfs event descriptions, and with power management through exported suspend/resume helpers.

## Risks
Counter saturation is the dominant design constraint; if the poll interval is too long, event loss is unavoidable and only partially detectable via a ratelimited warning. The PMU is system-wide rather than per-task, so event validation rejects sampling and task-attached use; misuse would otherwise produce misleading data.

## Test/Build Signals
Build signal is `CONFIG_CACHE_L2X0_PMU && CONFIG_PERF_EVENTS`. Runtime signals include PMU registration under names `l2c_220` or `l2c_310`, visible sysfs `events/*` entries, and the saturation warning if polling is insufficient. Perf counting accuracy across suspend/resume and CPU hotplug is the main behavioral test.
