# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_noc_pmu.c

## Purpose
`hisi_uncore_noc_pmu.c` implements the HiSilicon Network-on-Chip uncore PMU driver. It exposes NoC flow, buffer, failure, and cycle events with channel and optional global trace-tag filtering, using the shared HiSilicon uncore PMU framework for perf lifecycle and CPU migration.

## Important APIs/data structures
- `struct hisi_noc_pmu_regs` stores version, global control, event control base, counter base, and overflow status offsets.
- NoC has four 64-bit counters, per-counter event type/channel/enable fields, and a global PMU/trace-tag control register.
- Format fields are `event` in `config`, channel `ch` in `config1:0-2`, and global trace-tag enable `tt_en` in `config1:3`.
- `hisi_uncore_noc_ops` includes filter callbacks and stubs for interrupt enable/disable because this hardware does not support counter interrupts in the usual path.

## Control flow
Probe initializes topology and requires SCL, index, and sub IDs, maps MMIO, loads ACPI match data, fills common PMU metadata, reads the identifier, registers CPU hotplug with devm cleanup, initializes the common PMU, creates a `hisi_scl<scl>_noc<idx>_<sub>` PMU name, and registers perf. Event allocation first checks the global trace-tag setting against already scheduled events, then delegates to the common allocator. Filter enable writes the per-counter channel selector, defaulting channel 0 to hardware channel `0x7`, and optionally sets the global trace-tag enable bit. Filter disable clears trace-tag only when the last event is being removed.

## Dependencies
The driver depends on ACPI ID `HISI04E0`, platform MMIO resources, topology properties, shared `hisi_uncore_pmu` APIs, CPU hotplug, and perf core.

## Integration points
The shared uncore framework supplies sysfs cpumask and identifier groups, generic event lifecycle, and CPU migration. Userspace sees NoC-specific event aliases and format fields under the `hisi_scl*_noc*_*` PMU.

## Risks
- Trace-tag filtering is global, so all concurrently scheduled events must agree; the allocator returns `-EAGAIN` when they do not.
- Channel value zero resets counters in hardware, so the driver substitutes the default channel before enabling filters.
- Interrupt enable callbacks are stubs; overflow status helpers exist but normal interrupt support is limited by hardware behavior.
- The `check_event` value is a bitmask field definition rather than a simple max event number, so generic validation assumptions should be reviewed before reuse.

## Test/build signals
Build requires `CONFIG_HISI_PMU`. Runtime signals include ACPI enumeration of `HISI04E0`, PMU names with SCL/index/sub IDs, channel-filtered event counts, rejection of mixed trace-tag groups, no writes of channel zero during start, and successful hotplug migration through the dynamic `perf/hisi/noc:online` state.
