# Research: sources/linux/drivers/perf/thunderx2_pmu.c

## Purpose

This file implements the Cavium/Marvell ThunderX2 uncore PMU driver. It discovers ACPI-described L3C, DMC, and CCPI2 uncore PMU devices, registers each as a perf PMU, and provides polling-based accounting for 32-bit L3C/DMC counters plus direct 64-bit accounting for CCPI2 counters.

## Important APIs/Data Structures

- `struct tx2_uncore_pmu` is the per-PMU state: perf PMU, MMIO base, type, active counter bitmap, event pointers, hrtimer, selected CPU, sysfs groups, and type-specific start/stop/init callbacks.
- `enum tx2_uncore_type` distinguishes L3C, DMC, CCPI2, and invalid devices.
- Format/event sysfs groups expose type-specific event encodings and aliases.
- Type-specific callbacks initialize counter register bases and program L3C, DMC, or CCPI2 event registers.

## Control Flow

- `tx2_uncore_driver_init()` installs a CPU hotplug state and registers the ACPI platform driver.
- `tx2_uncore_probe()` walks child ACPI devices under the root uncore node and calls `tx2_uncore_pmu_add()` for supported PMU types.
- `tx2_uncore_pmu_init_dev()` maps resources, fills type-specific limits, prorate factors, names, callbacks, event ranges, and hrtimer use.
- Event init rejects wrong PMU type, sampling, task-attached events, invalid CPUs, invalid event IDs, and groups exceeding available counters.
- L3C/DMC start paths program 32-bit counters and rely on a 2-second hrtimer to update before overflow; CCPI2 programs edge-sensitive 64-bit counters and avoids the hrtimer.

## Dependencies

- ACPI namespace/resource APIs, perf core, cpuhotplug, hrtimer, MMIO accessors, and platform device support.
- ACPI IDs `CAV901C` for the root and `CAV901D/F/E` for L3C/DMC/CCPI2 child devices.

## Integration Points

- Perf userspace sees PMUs named like `uncore_l3c_<node>`, `uncore_dmc_<node>`, and `uncore_ccpi2_<node>`.
- CPU hotplug callbacks pick a CPU local to the NUMA node and migrate perf contexts if that CPU goes offline.
- Hrtimer callbacks are part of the accounting model for L3C/DMC because those counters lack overflow interrupts.
- Remove unregisters matching PMUs and removes hotplug instances for the node.

## Risks

- L3C and DMC counters are 32-bit and interruptless; the hrtimer interval must be short enough to avoid unobserved wrap.
- DMC and L3C counts are prorated from sampled channels, so counts are estimates based on hardware topology assumptions.
- ACPI discovery and resource parsing are mandatory; missing child devices or malformed `_CRS` resources prevent PMU registration.
- CPU hotplug must cancel hrtimers and migrate contexts to avoid callbacks running on an offline CPU.

## Test/Build Signals

- Build signal is successful compilation with ACPI, perf events, hrtimer, and CPU hotplug support.
- Runtime signal is dmesg registration of uncore PMUs and sysfs PMU directories with event aliases.
- Perf smoke tests should cover one L3C event, one DMC event, and one CCPI2 event where hardware is present.
- Long-running `perf stat` on L3C/DMC should show stable monotonic counts without wrap artifacts across hrtimer updates.
