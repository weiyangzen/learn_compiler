# Research: sources/linux/drivers/perf/nvidia_t410_cmem_latency_pmu.c

## Purpose

This file implements the NVIDIA Tegra410 CPU memory latency PMU driver. It exposes cycle, memory-controller request, and accumulated outstanding-request counters across 14 CMEM latency instances, using broadcast control registers and no perf interrupts.

## Important APIs and Data Structures

- `struct cmem_lat_pmu` holds the perf PMU, device metadata, PMU name/identifier, broadcast and per-instance MMIO bases, associated and active CPU masks, hotplug node, and logical event allocation state.
- `struct cmem_lat_pmu_hw_events` tracks up to 32 logical active events.
- `read_counter_fn[]` dispatches event reads to cycle, request, or AOR aggregation functions.
- Sysfs groups expose identifier, event format, event aliases, active cpumask, and associated CPU mask.
- `cmem_lat_pmu_cg_ctrl()` and `cmem_lat_pmu_ctrl()` write broadcast clock-gate and PMU control registers.

## Control Flow

Module init creates a dynamic hotplug state and registers the platform driver. Probe reads the ACPI companion UID as socket ID, allocates PMU state and a socket-based name, maps 14 instance resources plus one broadcast resource, builds associated CPUs from NUMA node/socket, adds the PMU to hotplug, clears hardware counters through broadcast control, and registers the PMU.

Event init validates event type, rejects sampling/per-task mode, requires the requested CPU to be associated with the PMU, pins to the active CPU, validates group capacity with a fake bitmap, and stores event type in `hw.config`. PMU enable turns on clock gating and counters if any event is active. PMU disable stops counters, updates every active event before counters are cleared, clears counters, and disables clock gating.

## Dependencies

The file depends on ACPI platform devices, perf core, CPU hotplug, cpumasks, platform MMIO resources, and MMIO read/write helpers.

## Integration Points

ACPI ID `NVDA2021` binds the driver. The PMU name is `nvidia_cmem_latency_pmu_<socket>`. Userspace integrates through sysfs aliases `cycles`, `rd_req`, and `rd_cum_outs`, plus `cpumask` and `associated_cpus`.

## Risks

The PMU declares `PERF_PMU_CAP_NO_INTERRUPT` and only warns on overflow status during reads, so infrequent reads can lose wrap information. Request and AOR events sum three memory-controller counters across 14 instances, which assumes all mapped instances are valid and comparable. Active CPU selection depends on CPUs being associated with the ACPI UID/socket. Since counters reset on PMU disable, the update-before-clear ordering is critical.

## Test and Build Signals

Build signals include ACPI match table generation and successful use of dynamic CPU hotplug state. Runtime signals are mapping of all 15 resources, PMU registration under the socket-specific name, counter clear at probe, active CPU assignment, hotplug migration, visible sysfs attributes, and correct monotonic perf counts across enable/disable cycles.
