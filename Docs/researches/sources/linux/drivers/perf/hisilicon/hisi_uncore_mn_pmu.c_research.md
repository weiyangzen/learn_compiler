# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_mn_pmu.c

## Purpose
`hisi_uncore_mn_pmu.c` implements the HiSilicon MN uncore PMU driver for DVM/barrier/request count and latency events. It defines MN register operations, event aliases, topology naming, dynamic CPU hotplug state, and counter flushing for latency accuracy.

## Important APIs/data structures
- `struct hisi_mn_pmu_regs` abstracts version, dynamic control, performance control, interrupt, event control, event type, and counter register offsets.
- MN has four 48-bit counters and 8-bit event selectors.
- `hisi_uncore_mn_ops` supplies event type programming, counter read/write, counter control, interrupt control, and start/stop hooks to the common uncore framework.
- `hisi_mn_pmu_counter_flush` toggles a dynamic control bit and polls for completion before final counter reads after stopping.

## Control flow
Module init allocates a dynamic CPU hotplug state and registers the platform driver. Probe initializes topology, requiring SCL and index IDs, maps MMIO, initializes IRQs, loads match data, fills common PMU metadata, reads the version, registers the hotplug instance with devm cleanup, initializes the common PMU, registers a `hisi_scl<scl>_mn<idx>` PMU, and registers devm PMU cleanup. Stop clears the performance enable bit and flushes pending dynamic requests before counters are read by the shared framework.

## Dependencies
The driver depends on ACPI ID `HISI0222`, platform MMIO/IRQ resources, device properties for topology, `readl_poll_timeout_atomic`, the shared HiSilicon uncore PMU framework, CPU hotplug, and perf core.

## Integration points
The shared framework handles perf lifecycle, IRQ service, cpumask/identifier sysfs, and CPU migration. This file deliberately suppresses bind attributes because safe unbind during sampling is not implemented.

## Risks
- Counter flushing can time out, producing a warning and potentially slightly inflated latency counts.
- The comment mentions eight selector slots while the PMU exposes four counters; register packing still uses common event-type shift helpers and should be checked for future counter-count changes.
- No remove callback is provided beyond devm actions and driver unload, reflecting the stated unsafe unbind limitation.
- Topology properties are required for stable PMU naming.

## Test/build signals
Build requires `CONFIG_HISI_PMU` and shared uncore support. Runtime signals include ACPI enumeration of `HISI0222`, `hisi_scl*_mn*` PMUs, visible MN event aliases, dynamic hotplug callback registration under `perf/hisi/mn:online`, successful latency event reads without repeated flush timeouts, and shared overflow handling.
