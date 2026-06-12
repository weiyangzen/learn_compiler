# Research: sources/linux/drivers/perf/nvidia_t410_c2c_pmu.c

## Purpose

This file implements the NVIDIA Tegra410 C2C PMU driver for NVLINK, NVCLINK, and NVDLINK interfaces. It exposes link traffic and outstanding-request counters, aggregates selected instances by peer filters, and registers a no-interrupt uncore PMU per socket/interface.

## Important APIs and Data Structures

- `struct nv_c2c_pmu_data` describes each C2C type: type ID, number of instances, and PMU name format.
- `struct nv_c2c_pmu` stores ACPI/device metadata, peer type/count, peer-to-instance bitmaps, filter defaults, hardware event allocation state, associated/active CPU masks, attribute groups, per-instance MMIO bases, and broadcast MMIO base.
- `struct nv_c2c_pmu_hw_events` tracks up to 32 logical active events.
- `read_reg64_hilohi()` reads split 64-bit registers through a high-low-high sequence to avoid torn values.
- Attribute groups vary by peer type: GPU peers expose a `gpu_mask` format, while CPU and CXL memory peers expose narrower event tables.

## Control Flow

Module init creates a dynamic CPU hotplug state and registers the platform driver. Probe initializes PMU metadata from ACPI companion data and UID, parses peer filters from device properties or NVDLINK defaults, maps every instance plus a broadcast resource, builds associated CPU masks by socket, adds hotplug state, creates a `struct pmu`, and registers it under a type-specific name.

Event init validates event type, rejects sampling and per-task mode, requires the requested CPU to be associated with the PMU, pins the event to the active CPU, validates group capacity using a fake allocation bitmap, and stores the event type in `hw.config`. Read builds a peer filter bitmap from `config1` and `filter_default`, iterates selected peer instances, checks overflow status, returns the first instance cycle counter for cycle events, and sums all selected instances for other events. PMU enable writes `C2C_CTRL` through broadcast MMIO; PMU disable stops counters, updates active events, and resets `prev_count`.

## Dependencies

Dependencies include ACPI platform enumeration, device properties, Linux perf core, CPU hotplug, cpumasks, bitmaps, MMIO accessors, and platform resource mapping.

## Integration Points

ACPI IDs `NVDA2023`, `NVDA2022`, and `NVDA2020` select NVLINK, NVCLINK, and NVDLINK data. Device properties such as `cpu_en_mask`, `gpu0_en_mask`, and `gpu1_en_mask` determine peer filters and sysfs format. Userspace sees `events`, `format`, `cpumask`, `associated_cpus`, `identifier`, and `peer` sysfs attributes.

## Risks

The driver is no-interrupt and only warns on overflow status, so counts can be inaccurate if counters wrap before reads. Event capacity is logical rather than tied to programmable hardware counters because the hardware counters are read-only aggregated counters. Peer filter masks rely on firmware properties; missing GPU masks cause probe failure. The source shows a duplicated event format attribute in the GPU format array, which is harmless-looking but should be compile/runtime reviewed for duplicate sysfs entries.

## Test and Build Signals

Build signals include ACPI match data, dynamic hotplug state, and platform resource mapping for all instance resources plus broadcast. Runtime signals are PMU registration with names like `nvidia_nvlink_c2c_pmu_<socket>`, correct peer sysfs output, filter behavior for GPU masks, active CPU migration on hotplug, and nonzero aggregated counts for cycle and traffic events.
