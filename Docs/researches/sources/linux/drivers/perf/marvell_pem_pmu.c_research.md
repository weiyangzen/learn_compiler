# Research: sources/linux/drivers/perf/marvell_pem_pmu.c

## Purpose

This file implements the Marvell PEM, or PCIe root complex, PMU driver. It exposes fixed free-running 64-bit PCIe/ATS counters through perf, without programmable event selection or overflow interrupts.

## Important APIs and Data Structures

- `enum pem_events` defines the supported inbound, outbound, and ATS counter IDs.
- `eventid_to_offset_table` maps each event ID to a fixed MMIO counter offset.
- `struct pem_pmu` stores the perf PMU, MMIO base, active CPU, device pointer, and hotplug node.
- `pem_perf_attr_groups` exposes `events`, `format`, and `cpumask` sysfs groups.
- Perf callbacks are implemented by `pem_perf_event_init()`, `pem_perf_event_add()`, `pem_perf_event_start()`, `pem_perf_event_stop()`, `pem_perf_event_del()`, and `pem_perf_event_update()`.

## Control Flow

Module init registers a fixed CPU hotplug state with an offline callback, then registers the platform driver. Probe allocates PMU state, maps resource 0, fills a `struct pmu`, chooses the current CPU for counting, creates a name from the resource start address, adds the hotplug instance, and registers the PMU.

Event init validates PMU type, event ID range, no sampling/task mode, CPU presence, and no mixed hardware PMU groups. It pins the event to the PMU CPU. Add uses the event ID directly as `hw.idx`. Start snapshots the current free-running hardware counter into `prev_count`. Read/update computes `new - prev` and accumulates it into the perf count. Stop optionally updates and marks the event stopped.

## Dependencies

The file depends on ACPI platform enumeration, platform MMIO resources, Linux perf core, CPU hotplug, and relaxed 64-bit MMIO reads.

## Integration Points

ACPI ID `MRVL000E` binds the platform driver. Userspace sees PMU names like `mrvl_pcie_rc_pmu_<addr>` and event aliases under sysfs. CPU hotplug migrates perf context to another online CPU if the current owner goes offline.

## Risks

All counters are free-running and fixed, so multiple events for the same hardware counter are allowed by the code but share the same underlying value. There is no overflow interrupt; correctness depends on reading often enough for 64-bit counters. The source calls `cpuhp_state_add_instance_nocalls()` without checking its return in probe, so hotplug registration failure would not prevent perf registration. Event names with `_partid` suggest partition-specific hardware semantics not modeled by the perf config format.

## Test and Build Signals

Build signals include ACPI table compilation and perf callback registration. Runtime signals are PMU registration under `mrvl_pcie_rc_pmu_<addr>`, readable `events` and `cpumask`, valid rejection of event IDs `>= PEM_EVENTIDS_MAX`, stable deltas from free-running counters, and CPU hotplug migration.
