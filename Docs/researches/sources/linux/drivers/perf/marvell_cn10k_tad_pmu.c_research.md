# Research: sources/linux/drivers/perf/marvell_cn10k_tad_pmu.c

## Purpose

This file implements the Marvell CN10K LLC-TAD PMU driver. It aggregates counters across multiple TAD regions, exposes TAD event aliases, and registers a no-interrupt perf PMU for LLC traffic and allocation/hit measurements.

## Important APIs and Data Structures

- `struct tad_region` holds one mapped TAD PMU region base.
- `struct tad_pmu` embeds `struct pmu`, region array/count, active CPU, hotplug node, active event pointers, and counter allocation bitmap.
- `struct tad_pmu_data` carries the hardware version selected by ACPI or OF match data.
- `TAD_PFC(counter)` and `TAD_PRF(counter)` compute counter and event-select register offsets.
- Separate event attribute groups support original CN10K TAD events and Odyssey-specific TAD events.

## Control Flow

Module init allocates a dynamic CPU hotplug state and registers the platform driver. Probe reads device match data and required properties `marvell,tad-page-size`, `marvell,tad-pmu-page-size`, and `marvell,tad-cnt`. It maps each distributed TAD PMU page, initializes the perf PMU callbacks, selects attribute groups by version, picks the current CPU, adds the PMU to hotplug, and registers the PMU as `tad`.

Event init requires the event to be disabled and off, pins it to the PMU CPU, and stores the raw config. Add allocates one of eight hardware counters. Start clears each region's counter and writes the selected event ID to each region's profile register. Read sums the selected counter value from all mapped regions. Stop writes zero to the profile registers, reads final counts, and marks the event stopped/up-to-date.

## Dependencies

Dependencies include platform/ACPI/OF enumeration, device properties, MMIO accessors, Linux perf core, CPU hotplug, and bitmap helpers.

## Integration Points

OF compatible `marvell,cn10k-tad-pmu` and ACPI IDs `MRVL000B` and `MRVL000D` bind the driver. Userspace integrates through `events`, `format`, and `cpumask` sysfs groups. CPU hotplug migrates the PMU context to another online CPU when the owning CPU goes offline.

## Risks

The driver registers all instances under the fixed PMU name `tad`, so multiple platform devices may need name conflict handling by the perf core. Event init does not validate the raw event range directly; it relies on userspace aliases and hardware behavior. Counter values are summed across regions, so region mapping count and address stepping must match firmware properties. The PMU declares `PERF_PMU_CAP_NO_INTERRUPT`, so long-running events rely on polling reads and counter width.

## Test and Build Signals

Build signals include ACPI/OF match paths and dynamic hotplug state setup. Runtime signals are successful property parsing, all TAD regions mapped, `tad` PMU registration, event counting across multiple regions, no-interrupt perf operation, and CPU hotplug migration. Tests should include both TAD v1 and Odyssey v2 event attribute groups.
