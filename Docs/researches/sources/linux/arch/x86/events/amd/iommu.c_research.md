# Research: sources/linux/arch/x86/events/amd/iommu.c

## Purpose
Implements the AMD IOMMU performance-counter PMU for perf, exposing per-IOMMU counting events through a standard PMU interface.

## Important APIs/Data Structures
Key functions are `perf_iommu_event_init`, `perf_iommu_start`, `perf_iommu_stop`, `perf_iommu_read`, `perf_iommu_add`, `perf_iommu_del`, `init_one_iommu`, and `amd_iommu_pc_init`. The main structure is `struct perf_amd_iommu`, which wraps a `struct pmu`, the target `struct amd_iommu`, bank/counter limits, a counter-assignment bitmap, and a spinlock.

## Control Flow
Initialization first checks global IOMMU PMU support, allocates the dynamic sysfs event-attribute array, and then iterates over all detected IOMMUs, registering one PMU instance per hardware IOMMU. Event creation rejects sampling and per-task mode, stores the raw config fields, and allocates an available bank/counter pair from the shared assignment mask. Start enables the match registers and optionally zeros the hardware counter; stop reads the 48-bit count before disabling the event, and delete releases the bank/counter slot.

## Dependencies
Depends on AMD IOMMU perf-counter helper APIs from the IOMMU subsystem (`amd_iommu_pc_*`, `get_amd_iommu`, `amd_iommu_get_num_iommus`), the x86 perf core, and the register index constants in `iommu.h`.

## Integration Points
This file exposes each IOMMU as its own perf PMU device, with sysfs `format`, `events`, and `cpumask` groups. It extends the AMD perf feature surface beyond CPU counters into I/O translation hardware monitoring.

## Risks
The PMU is shared across CPUs and devices, so allocation and accounting must be serialized correctly. The shift math used for bank/counter assignment and the ordering of read-before-disable to survive power gating are both subtle points where bugs would produce lost counts or resource leaks.

## Test/Build Signals
Build signals are successful registration of one or more `amd_iommu_*` PMUs when AMD IOMMU PC support is present. Runtime signals are visible per-IOMMU event-source devices, valid event attribute strings, stable bank/counter allocation under concurrent perf use, and monotonically increasing counts for configured IOMMU events.
