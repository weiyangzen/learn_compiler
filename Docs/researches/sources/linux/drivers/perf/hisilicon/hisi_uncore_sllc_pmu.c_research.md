# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_sllc_pmu.c

## Purpose

This file implements the HiSilicon SLLC uncore PMU driver. It supports SLLC v2 and v3 register layouts, exposes SLLC event aliases and filters, and supplies SLLC-specific hardware operations to the shared HiSilicon uncore PMU framework.

## Important APIs and Data Structures

- `struct hisi_sllc_pmu_regs` abstracts all SLLC register offsets and bit shifts that differ between v2 and v3.
- `hisi_sllc_v2_pmu_regs` and `hisi_sllc_v3_pmu_regs` are the concrete register maps selected by ACPI match data.
- `HISI_PMU_EVENT_ATTR_EXTRACTOR(...)` defines accessors for target ID min/max, source ID command/mask, and trace tag enable.
- `hisi_uncore_sllc_ops` provides the common framework with SLLC implementations for counter control, event type programming, interrupts, and filters.
- Sysfs groups expose `format`, a v2-style `events` table, shared cpumask, and identifier attributes.

## Control Flow

Module init creates a multi-instance CPU hotplug state and registers the SLLC platform driver. Probe allocates `struct hisi_pmu`, initializes topology and MMIO, reads the version register through the selected register map, requests the common HiSilicon IRQ handler, names the PMU as `hisi_sccl%d_sllc%d`, adds the PMU to hotplug, initializes common perf callbacks, and registers with perf.

Event start flows through the common framework into SLLC ops. The driver writes the 8-bit event ID into the proper event-type register, optionally enables trace tag/source/target filters in `perf_ctrl`, unmasks the counter interrupt, enables the counter in `event_ctrl`, and relies on global enable through `SLLC_PERF_CTRL_EN`.

## Dependencies

Dependencies include ACPI platform matching, CPU hotplug, IRQ handling, Linux perf core, MMIO accessors, and the exported HiSilicon uncore framework.

## Integration Points

ACPI IDs `HISI0263` and `HISI0264` select v2 or v3 register maps. `hisi_uncore_pmu_init_topology()` must provide `sccl_id` and `index_id` for naming and CPU association. Common framework callbacks manage allocation, perf lifecycle, IRQ dispatch, and hotplug migration.

## Risks

The v2/v3 register map is centralized in `struct hisi_sllc_pmu_regs`; wrong offsets or shifts silently program the wrong hardware fields. Filter enable bits are shared in `perf_ctrl`, so overlapping events with different filter requests can clear each other's filter state when stopped. `tgtid_is_valid()` requires `max > 0` and `max >= min`, which makes an all-zero range mean disabled. The driver sets `check_event = SLLC_NR_EVENTS`, while event IDs are 8-bit; boundary behavior should be validated against expected raw event ranges.

## Test and Build Signals

Build coverage should include both v2 and v3 ACPI match data and the common HiSilicon object. Runtime signals are successful probe, PMU names under `hisi_sccl*_sllc*`, readable identifier/cpumask/events sysfs files, working filtered and unfiltered `perf stat` events, overflow IRQ handling, and CPU hotplug migration with IRQ affinity updates.
