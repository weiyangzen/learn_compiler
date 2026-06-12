# Research: sources/linux/drivers/perf/qcom_l2_pmu.c

## Purpose

This file implements the Qualcomm Kryo L2 cache PMU driver. It exposes a logical perf PMU over one or more per-cluster hardware PMUs, programs L2 events through indirect system registers, handles overflow IRQs, and migrates cluster ownership across CPU hotplug.

## Important APIs and Data Structures

- `struct l2cache_pmu` is the aggregate PMU registered with perf. It tracks all clusters, a PMU-active cpumask, a per-CPU pointer to the owning `cluster_pmu`, and total counter count.
- `struct cluster_pmu` represents one hardware L2 PMU cluster with event slots, used counter/group bitmaps, IRQ, cluster ID, owner CPU, cluster CPU mask, and a spinlock for `L2PMRESR`.
- `cluster_pmu_*` helpers wrap indirect register access through `kryo_l2_get_indirect_reg()` and `kryo_l2_set_indirect_reg()`.
- `l2_cache_get_event_idx()` allocates counters and enforces one event per L2 event group, with a dedicated cycle counter index.
- Sysfs groups expose raw event format fields, cpumask, and standard event aliases.

## Control Flow

The driver is registered with `device_initcall()`, which sets up a CPU hotplug state and registers the platform driver. Probe creates the aggregate PMU, reads the number of counters from `L2PMCR`, allocates per-CPU cluster pointers, computes the cycle counter index and present mask, scans child devices to create `cluster_pmu` objects and request IRQs, adds the PMU to hotplug, and registers it as `l2cache_0`.

On CPU online, the driver associates CPUs to clusters using MPIDR affinity, chooses one online CPU as cluster owner, resets the cluster PMU, sets IRQ affinity, and enables the IRQ. Event init validates raw event encoding, rejects sampling/per-task mode and mixed PMU groups, enforces same-cluster group placement and group-column exclusion, and pins the event to the cluster owner CPU. Start reloads the counter halfway, programs either the cycle counter or event type/group/resource selector/filter, enables interrupt, and enables the counter. IRQ handling reads and clears overflow status, updates affected events, and reloads periods.

## Dependencies

The file depends on ACPI platform enumeration, child platform devices for clusters, CPU hotplug, perf core, IRQ APIs, ARM MPIDR accessors, local64 accounting, spinlocks, and Qualcomm Kryo L2 indirect register accessors from `soc/qcom/kryo-l2-accessors.h`.

## Integration Points

ACPI ID `QCOM8130` binds the aggregate platform device. Child devices provide cluster UIDs and IRQs. Userspace sees `l2cache_0` with `events`, `format`, and `cpumask`. CPU hotplug controls which CPU programs each cluster and where overflow IRQs are delivered.

## Risks

The driver assumes MPIDR affinity levels encode cluster IDs as documented in comments; firmware or CPU topology changes can break CPU-to-cluster association. Event groups are constrained by L2 event group columns and same-owner CPU placement. Indirect register access is per-current CPU/cluster, so perf callback CPU pinning and hotplug migration are correctness-critical. Non-cycle counters are 32-bit and rely on IRQ reload before double wrap.

## Test and Build Signals

Build signals include access to Qualcomm Kryo L2 accessor definitions, ACPI match compilation, and child-device probing. Runtime signals are detection of hardware L2 PMU clusters, successful IRQ requests with `IRQF_NO_AUTOEN`, `l2cache_0` registration, CPU online association logs, valid rejection of conflicting same-group events, overflow IRQ accounting, and owner migration when a cluster's managing CPU goes offline.
