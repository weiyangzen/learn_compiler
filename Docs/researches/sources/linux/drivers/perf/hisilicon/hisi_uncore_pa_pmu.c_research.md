# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_pa_pmu.c

## Purpose

This file implements the HiSilicon Protocol Adapter uncore PMU driver. It binds ACPI-described PA PMU platform devices, maps their MMIO registers, exposes perf events and filters through sysfs, and plugs PA-specific register operations into the shared HiSilicon uncore PMU framework from `hisi_uncore_pmu.h` and `hisi_uncore_pmu.c`.

## Important APIs and Data Structures

- `struct hisi_pa_pmu_int_regs` records the interrupt mask, clear, and status register offsets. It lets H32 and H60 variants share the same interrupt helpers while using different register layouts.
- `HISI_PMU_EVENT_ATTR_EXTRACTOR(...)` creates accessors for `config1` fields: target ID command/mask, source ID command/mask, and trace tag enable.
- `hisi_uncore_pa_ops` is the file's main integration table. It supplies PA implementations for event type programming, counter read/write, global counter start/stop, interrupt masking, interrupt status, and filter enable/disable.
- `hisi_h32pa_v2`, `hisi_h32pa_v3`, and `hisi_h60pa` are `struct hisi_pmu_dev_info` records selected by ACPI match data. They control sysfs event groups and interrupt register layout.
- Sysfs attributes expose `format`, variant-specific `events`, shared `cpumask`, and shared `identifier`.

## Control Flow

Module initialization registers a multi-instance CPU hotplug state for PA PMUs, then registers the platform driver. `hisi_pa_pmu_probe()` allocates `struct hisi_pmu`, calls `hisi_pa_pmu_dev_probe()`, builds a name like `hisi_sicl%d_%s%d`, adds the PMU to the hotplug state, initializes generic perf callbacks with `hisi_pmu_init()`, and registers the PMU with perf.

Device setup reads topology via `hisi_uncore_pmu_init_topology()`, requires `sicl_id` and `index_id`, obtains ACPI match data, maps MMIO resource 0, reads `PA_PMU_VERSION`, and installs the generic HiSilicon IRQ handler via `hisi_uncore_pmu_init_irq()`.

At event start, the common framework calls PA ops to write the event code into `PA_EVENT_TYPE0/1`, optionally configure trace tag/source/target filters, unmask the counter interrupt, and set the enable bit in `PA_EVENT_CTRL`. Global enable is controlled by `PA_PERF_CTRL_EN`.

## Dependencies

This driver depends on ACPI platform enumeration, Linux perf core APIs, CPU hotplug APIs, MMIO accessors (`readl`, `writel`, `readq`, `writeq`), and the exported HiSilicon uncore PMU framework namespace `HISI_PMU`.

## Integration Points

The file imports `hisi_uncore_pmu.h` and calls exported framework helpers for IRQ handling, topology discovery, CPU hotplug migration, perf callback initialization, event index allocation, and sysfs support. ACPI IDs `HISI0273`, `HISI0275`, and `HISI0274` select PA variant metadata. Registered PMU names encode SICL, PMU type, and index so userspace can address distinct PA blocks.

## Risks

Filter registers are shared at PMU scope, so simultaneous events with different `config1` filters can interfere unless hardware or scheduling rules guarantee compatible usage. H60 clear-on-write interrupt behavior is represented by using the status register as `clear_offset`, so variant metadata must be exact. Event validity is limited by `PA_EVTYPE_MASK`, while sysfs lists only selected aliases; raw event users can still program other 8-bit event IDs.

## Test and Build Signals

Build coverage should include this file together with `hisi_uncore_pmu.c` because it imports symbols from namespace `HISI_PMU`. Runtime signals are successful ACPI probe, PMU registration under the generated `hisi_sicl...` name, readable `identifier`, `cpumask`, and `events` sysfs files, and functional `perf stat -e <pa-pmu>/<event>/` counting. The visible source has normal module metadata and ACPI table declarations for module alias generation.
