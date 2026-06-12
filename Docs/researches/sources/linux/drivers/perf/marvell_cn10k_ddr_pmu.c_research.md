# Research: sources/linux/drivers/perf/marvell_cn10k_ddr_pmu.c

## Purpose

This file implements the Marvell CN10K and Odyssey DDR controller PMU driver. It exposes programmable DDR controller events plus fixed free-running read/write counters, handles overflow by polling with an hrtimer, and supports platform differences through operation and data tables.

## Important APIs and Data Structures

- `struct cn10k_ddr_pmu` stores the PMU, MMIO base, platform data, operation table, active CPU, active events, event slots, hrtimer, and hotplug node.
- `struct ddr_pmu_platform_data` describes register offsets, counter masks, and platform identity for CN10K and Odyssey.
- `struct ddr_pmu_ops` abstracts free-running counter enable/clear and overflow handling for CN10K versus Odyssey.
- `cn10k_ddr_perf_alloc_counter()` maps event IDs to one of eight generic counters or the fixed read/write counters.
- `ddr_perf_get_event_bitmap()` converts event IDs into hardware event bitmaps and enforces Odyssey-only event ranges.

## Control Flow

Module init registers a fixed CPU hotplug state and the platform driver. Probe allocates state, retrieves match data, maps MMIO resource 0, selects CN10K or Odyssey ops and attribute groups, configures CN10K manual mode when needed, chooses the current CPU, initializes the overflow hrtimer, adds hotplug state, and registers a named PMU based on the resource start address.

Event init rejects sampling and per-task usage, rejects mixed hardware PMU groups, and pins the event to the PMU CPU. Event add allocates a counter, starts the hrtimer on the first active event, writes the event bitmap for generic counters or clears fixed counters, and starts the counter if requested. Event stop disables the counter and optionally updates counts. Event delete frees the counter and cancels the timer when no events remain. The timer periodically checks fixed-counter wrap and generic-counter max values, then invokes platform-specific overflow handling.

## Dependencies

The file depends on platform/ACPI/OF enumeration, perf core, hrtimer, CPU hotplug, MMIO accessors, and module parameters. It relies on hardware counters being readable and resettable through documented DDR controller offsets.

## Integration Points

OF compatible `marvell,cn10k-ddr-pmu` and ACPI IDs `MRVL000A` and `MRVL000C` select platform data. Userspace sees `events`, `format`, and `cpumask` sysfs groups. The module parameter `poll_period_sec` controls overflow polling cadence.

## Risks

Counter allocation has mixed generic and fixed slots, so duplicate fixed read or write events would overwrite the slot pointer rather than allocate independent hardware. In `cn10k_ddr_perf_event_add()`, if `ddr_perf_get_event_bitmap()` fails after allocation and `active_events++`, the function returns without freeing the slot or decrementing activity. The check `counter > DDRC_PERF_NUM_COUNTERS` should be reviewed because the valid maximum index is `DDRC_PERF_NUM_COUNTERS - 1`. Poll-based overflow handling can lose counts if the poll period is too long for the event rate.

## Test and Build Signals

Build signals include ACPI/OF match table compilation, hrtimer use, and platform-specific ops selection. Runtime signals are PMU registration as `mrvl_ddr_pmu_<addr>`, visible CN10K or Odyssey event tables, event bitmap rejection for unsupported events, hrtimer start/cancel behavior, fixed read/write counter accounting across wrap, and CPU hotplug migration.
