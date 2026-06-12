# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_pmu.h

## Purpose

This header defines the shared contract between the HiSilicon uncore PMU framework and individual HiSilicon PMU drivers. It declares the common state structures, sysfs helper macros, event bitfield helpers, operation callbacks, and exported framework functions.

## Important APIs and Data Structures

- `struct hisi_uncore_ops` is the hardware abstraction layer. Child drivers provide callbacks for filter validation, event type programming, counter allocation, counter I/O, interrupt masking/status, global start/stop, and filter enable/disable.
- `struct hisi_pmu_dev_info` carries variant metadata: PMU name, sysfs attribute groups, counter width, valid event range, and a private pointer for driver-specific register tables.
- `struct hisi_pmu_hwevents` tracks live events and counter allocation bitmap.
- `struct hisi_pmu_topology` records SCCL/SICL/SCL, CCL, index, and submodule IDs. It is used for naming and CPU association.
- `struct hisi_pmu` embeds `struct pmu` and holds operations, topology, CPU masks, IRQ, MMIO base, counter count/width, and identifier.
- `HISI_PMU_FORMAT_ATTR`, `HISI_PMU_EVENT_ATTR`, and `HISI_PMU_EVENT_ATTR_EXTRACTOR` are local helper macros used by child PMU drivers.

## Control Flow

The header itself has no runtime flow. Its declarations shape how PMU-specific source files initialize a `struct hisi_pmu`: fill MMIO/topology/ops/attributes, call `hisi_pmu_init()`, then register with perf. Perf callbacks then call through `hisi_uncore_ops` to reach the PMU-specific hardware.

## Dependencies

The header depends on Linux bitfield, cpumask, device, module, perf event, platform device, kernel, and type definitions. It is tightly coupled to the Linux perf PMU model and to platform-device based HiSilicon uncore drivers.

## Integration Points

All HiSilicon files in this work item include this header. It exports shared sysfs groups and function prototypes implemented by `hisi_uncore_pmu.c`. Child drivers use `to_hisi_pmu()` to recover the enclosing PMU from a `struct pmu`, and use `HISI_GET_EVENTID()` to extract the low 8-bit event ID from `hw.config_base`.

## Risks

Changes to `struct hisi_uncore_ops` or `struct hisi_pmu` affect every child driver. `HISI_MAX_COUNTERS` is a hard array/bitmap limit, so any child PMU with more counters must update this contract. The topology union means SCCL/SICL/SCL are mutually represented in one storage slot; callers must interpret it consistently. Macro-generated sysfs attributes use compound literals, so usage must remain in static attribute arrays.

## Test and Build Signals

Build signals are header inclusion across the HiSilicon uncore PMU family and successful namespace imports from modules using exported functions. Useful compile coverage includes all child drivers because any prototype or layout mismatch appears at compile time. Runtime behavior is indirectly tested by successful child PMU registration, event scheduling, IRQ handling, and sysfs output.
