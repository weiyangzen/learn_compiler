# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_l3c_pmu.c

## Purpose
`hisi_uncore_l3c_pmu.c` implements HiSilicon L3 cache uncore PMU support across v1, v2, and v3 hardware. It supports normal L3C counters, optional extension counter regions, trace-tag and data-source filters, generation-specific event tables, and CPU/IRQ migration.

## Important APIs/data structures
- `struct hisi_l3c_pmu` wraps the common `struct hisi_pmu` and adds extension MMIO bases, extension IRQs, and extension count.
- `struct hisi_l3c_pmu_ext` indicates whether the generation supports extension events.
- Event format fields include `event`, optional `ext`, trace-tag request/core selectors, deprecated core selector, and data-source filters depending on generation.
- `L3C_HW_IDX` maps logical counter indexes to per-region hardware counter indexes; extension ranges are represented in the common used mask.
- `hisi_uncore_l3c_ops` adds filter and filter-check callbacks to the standard uncore operations.

## Control flow
Probe initializes SCCL/CCL topology, loads generation match data, maps the base region, reads the hardware version, initializes the primary IRQ, fills common PMU metadata, and, for v3 extension-capable hardware, maps extra resources and requests extra IRQs. Event allocation validates the requested extension range, stores the selected MMIO base in `hw.event_base`, and allocates from the normal or extension range. Start/stop enables only regions with active counters. Filter callbacks program request trace tags, core trace tags, and data source selection in the selected region. Custom hotplug callbacks call the common migration helpers and then update extension IRQ affinity.

## Dependencies
The driver depends on ACPI IDs `HISI0213`, `HISI0214`, and `HISI0215`, platform MMIO and IRQ resources, the shared HiSilicon uncore PMU framework, CPU hotplug, IRQ affinity, and perf core.

## Integration points
The shared uncore framework owns generic perf event lifecycle and identifier/cpumask sysfs. This file contributes generation-specific events and format groups, PMU names such as `hisi_sccl*_l3c*` or `hisi_sccl*_l3c*_*`, and extension IRQ handling for v3 hardware.

## Risks
- Extension event allocation stores an MMIO base in `hw.event_base`; any mismatch between logical counter indexes and bases corrupts reads/writes.
- Trace-tag core has both deprecated and current ABI fields; the driver rejects simultaneous use, but userspace compatibility must be preserved.
- Extension support is inferred from match data and platform IRQ/resource count; incomplete firmware resources prevent v3 extension probing.
- Interrupt status combines base and extension status bits, so bit shifting must match the common used-mask layout.

## Test/build signals
Build requires `CONFIG_HISI_PMU`. Runtime checks include generation-specific event visibility, valid `ext` filter rejection on non-extension hardware, correct extension resource/IRQ request on `HISI0215`, `perf stat` on normal and extension events, and IRQ affinity migration for both base and extension IRQs during CPU hotplug.
