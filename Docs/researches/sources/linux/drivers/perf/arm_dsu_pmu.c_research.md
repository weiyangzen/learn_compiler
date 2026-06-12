# Research: sources/linux/drivers/perf/arm_dsu_pmu.c

## Purpose
`arm_dsu_pmu.c` implements the perf driver for the Arm DynamIQ Shared Unit PMU. It exposes DSU common events, probes cluster counter capabilities through DSU system-register helpers, manages one active CPU per DSU cluster, and handles counter overflow interrupts.

## Important APIs/Data Structures
`struct dsu_pmu` is the main descriptor with a perf PMU, device pointer, raw spinlock for system-register access, active event slots, associated and active CPU masks, CPU hotplug node, number of event counters, IRQ, counter-width flags, cycle-counter presence, and PMCEID event-availability bitmap. `struct dsu_hw_events` contains the used-counter bitmap and event pointers.

Sysfs attributes expose format `event`, common event aliases such as cycles, bus access, memory error, bus cycles, and L3D cache events, plus active and associated CPU masks. Event visibility is controlled by `cpmceid_bitmap`, so unsupported common events are hidden.

## Control Flow
Module init registers a dynamic CPU hotplug state and the platform driver. Probe allocates the PMU descriptor, derives associated CPUs from DT `cpus` or ACPI cluster parentage, requests the IRQ, adds the hotplug instance, initializes perf callbacks, and registers the PMU. Hardware capability probing is deferred until a CPU in the cluster comes online: `dsu_pmu_probe_pmu()` reads PMCR for counter count, PMCEID registers for common events, probes whether event counters are 32-bit, and checks whether the cycle counter exists.

Event init rejects wrong PMU types, sampling, task-bound events, branch-stack filtering, and CPUs outside the DSU cluster. It pins the event to the active CPU, validates group counter availability, caches the event code, and records the 32-bit-counter flag. Event add reserves the dedicated cycle counter for cycles when present or the first free event counter, then optionally starts. Start programs the half-range period, writes event type for non-cycle counters, and enables counter interrupts. IRQ handling reads and clears overflow status, updates and reprograms overflowing events, and reports whether any active event was handled.

## Dependencies
The driver depends on platform devices, OF compatible `arm,dsu-pmu`, ACPI ID `ARMHD500`, perf uncore APIs, CPU hotplug, IRQ affinity, raw spinlocks, and architecture helpers from `<asm/arm_dsu_pmu.h>` for DSU system register access.

## Integration Points
The perf PMU callbacks provide enable/disable, event init/add/del/start/stop/read, and sysfs groups. CPU hotplug binds the PMU and IRQ to one online CPU in the associated cluster and migrates the perf context when that CPU goes offline. Event visibility integrates hardware PMCEID discovery into sysfs.

## Risks
DSU registers are accessed through CPU system-register helpers, so events must run on an associated active CPU. Capability probing is delayed until CPU online; event init before an active CPU exists fails. Counter width varies by DSU generation, and the cycle counter can be absent or RAZ/WI. Group validation uses a fake allocation bitmap; mistakes there would allow oversubscription. IRQ affinity failures are warned but not fatal in some paths.

## Test/Build Signals
Build signals include successful Arm architecture compilation with DSU PMU helpers and OF/ACPI variants. Runtime signals include PMUs named `arm_dsu_<id>`, populated associated/active CPU masks, visible events matching PMCEID bits, correct rejection of branch-stack and task-bound events, overflow IRQ count updates, and CPU hotplug migration. Tests should cover cycles on hardware with and without PMCCNTR, a non-cycle event, group overcommit, and 32-bit counter wrap.
