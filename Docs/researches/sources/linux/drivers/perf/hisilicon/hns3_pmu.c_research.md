# Research: sources/linux/drivers/perf/hisilicon/hns3_pmu.c

## Purpose

This file implements the HNS3 PMU driver for a HiSilicon PCI endpoint device. It exposes perf counters for bandwidth, packet rate, latency, and interrupt-rate measurements, with event-specific filtering by global, port, traffic class, function, queue, or interrupt.

## Important APIs and Data Structures

- `struct hns3_pmu` holds PCI device state, MMIO base, IRQ, active CPU, identifier, hardware clock frequency, BDF range, and up to eight active hardware events.
- `struct hns3_pmu_event_attr` pairs a perf event code with a bitmask of supported hardware filter modes.
- `HNS3_PMU_FILTER_ATTR(...)` generates accessors for event type, subevent, ext-counter selection, port, TC, BDF, queue, interrupt, and global filter bits.
- `hns3_pmu_attr_groups` exposes event aliases, filter mode descriptions, perf format fields, cpumask, identifier, BDF range, and hardware clock frequency.
- `hns3_pmu_alloc_pmu()` builds the `struct pmu` callback table and reads static hardware metadata from BAR 2.

## Control Flow

Module init registers a CPU hotplug state and then the PCI driver. Probe allocates `struct hns3_pmu`, enables the PCI device, maps BAR 2, builds the PMU object, allocates an MSI vector, requests the interrupt, adds the PMU to hotplug, and registers with perf.

Event initialization validates type and unsupported sampling/task modes, assigns the current PMU CPU, temporarily allocates an index for filter validation, chooses a filter mode from `config1`, validates the group, and selects either the main counter or ext counter register as `hw.event_base`. Event add searches for a related active event so paired counter/ext-counter events can share hardware; otherwise it allocates a hardware slot. Start programs filter/control registers, zeroes counters, unmasks interrupt, and enables the hardware event. The IRQ handler clears overflow status for each slot.

## Dependencies

The driver depends on PCI core, MSI interrupts, Linux perf core, CPU hotplug, MMIO helpers including non-atomic 64-bit hi/lo access, polling helpers for queue validation, and standard bitmap/bitfield APIs.

## Integration Points

PCI ID `PCI_VENDOR_ID_HUAWEI:0xa22b` binds the driver. Userspace integrates through sysfs event aliases and filter formats. The PMU reports `hw_clk_freq`, `bdf_min`, and `bdf_max` to help interpret ratios and valid filters. CPU hotplug migrates perf context and IRQ affinity when the managing CPU goes offline.

## Risks

Filter mode selection is complex and event-specific; invalid BDF, queue, or unsupported filter combinations fail event creation. Event initialization calls `hns3_pmu_get_event_idx()` for validation before actual add, so allocation semantics deserve scrutiny because the final add path also allocates or shares slots. Related counter/ext-counter events share hardware, so deletion of one related event can affect `hw_events[idx]` ownership. The IRQ handler clears overflow but does not update software counts there, relying on hardware restart and later reads.

## Test and Build Signals

Build signals include successful PCI driver compilation with perf and MSI APIs. Runtime signals are BAR 2 mapping, MSI request, PMU registration as `hns3_pmu_sicl_<device_id>`, readable BDF range and clock sysfs files, event/filter mode aliases, valid rejection of unsupported filters, paired main/ext-counter event groups, and CPU hotplug migration. Hardware tests should include queue validation paths because they require QID request/done/miss register behavior.
