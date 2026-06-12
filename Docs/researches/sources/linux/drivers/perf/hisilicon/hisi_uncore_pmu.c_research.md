# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_pmu.c

## Purpose

This file is the shared framework for HiSilicon uncore PMU drivers. It provides common perf callbacks, event allocation, overflow interrupt handling, counter period accounting, sysfs helpers, topology parsing, and CPU hotplug migration for multiple HiSilicon PMU blocks.

## Important APIs and Data Structures

- `hisi_event_sysfs_show()`, `hisi_cpumask_sysfs_show()`, and `hisi_uncore_pmu_identifier_attr_show()` implement reusable sysfs output for event aliases, active CPU, associated CPUs, and PMU identifier.
- `hisi_validate_event_group()` rejects mixed hardware PMU groups and groups needing more counters than the PMU owns.
- `hisi_uncore_pmu_get_event_idx()` allocates a free counter from `hisi_pmu_hwevents.used_mask`.
- `hisi_uncore_pmu_isr()` is the generic overflow handler. It reads PMU-specific interrupt status through `ops`, clears each overflow, updates the perf count, and reloads the period.
- `hisi_pmu_init()` fills `struct pmu` callbacks with the common implementation and uses PMU-specific `attr_groups`.

## Control Flow

PMU-specific drivers allocate and initialize `struct hisi_pmu`, install their `struct hisi_uncore_ops`, then call `hisi_pmu_init()` before `perf_pmu_register()`. During event initialization, this framework validates type, rejects sampling and per-task attachment, requires a CPU, checks group capacity, checks the event ID against `check_event`, invokes optional filter validation, and forces the event onto `on_cpu`.

When perf adds an event, the framework allocates a counter index via the PMU-specific or generic `get_event_idx`, stores the event in `pmu_events.hw_events`, and starts it if requested. Start reloads the period, writes the event type, enables optional filters, unmasks interrupts, and enables the counter. Stop disables counter and interrupt, disables filters, and updates software counts.

CPU hotplug callbacks choose an associated CPU when possible, migrate perf context when the active CPU goes offline, and set IRQ affinity to the CPU managing the PMU.

## Dependencies

The framework depends on Linux perf core, IRQ APIs, CPU topology helpers, device properties, bitmap helpers, local64 accounting, and ARM CPU ID/MPIDR accessors. It also depends on PMU-specific `hisi_uncore_ops` implementations for all hardware register access.

## Integration Points

PMU-specific files import these exported symbols from namespace `HISI_PMU`. The framework exposes shared `hisi_pmu_cpumask_attr_group` and `hisi_pmu_identifier_group` for sysfs. Firmware properties `hisilicon,scl-id`, `hisilicon,ccl-id`, `hisilicon,idx-id`, and `hisilicon,sub-id` feed `struct hisi_pmu_topology`, which later drives PMU naming and CPU association.

## Risks

Correctness depends on each PMU-specific driver providing complete and consistent `ops`; a missing interrupt clear or wrong counter width causes bad accounting. Shared filter registers in child PMUs can make multi-event scheduling subtle. Hotplug behavior assumes topology properties and MPIDR decoding agree. The framework reduces the reload period to half the counter width to tolerate interrupt latency, but very high event rates can still wrap.

## Test and Build Signals

This file is a framework object and has no platform driver of its own; build signals are successful symbol export/import with PMU-specific modules and no namespace warnings. Runtime signals are child PMUs registering, `cpumask`, `associated_cpus`, and `identifier` sysfs files appearing, hotplug migration preserving active events, and overflow interrupts incrementing perf counts. The source is visibly central to multiple modules, so compile testing should include all HiSilicon uncore users in this subset.
