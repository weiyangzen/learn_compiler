# Research: sources/linux/drivers/iommu/intel/perfmon.h

## Purpose
Defines Intel IOMMU PMU register offsets, event/filter encodings, capability extraction macros, and PMU lifecycle prototypes.

## Important APIs/Data Structures
Key macros include `IOMMU_PMU_FILTER_*`, `IOMMU_PMU_CFG_*`, `IOMMU_PMU_CAP_REGS_STEP`, `iommu_cntrcap_*()`, `IOMMU_EVENT_CFG_*`, `iommu_event_select()`, and `iommu_event_group()`. Declares `alloc_iommu_pmu()`, `free_iommu_pmu()`, `iommu_pmu_register()`, and `iommu_pmu_unregister()` with stubs when `CONFIG_INTEL_IOMMU_PERF_EVENTS` is disabled.

## Control Flow
No standalone control flow; the header selects real implementation or stubs based on Kconfig.

## Dependencies
Used with Intel IOMMU register definitions from `iommu.h` and perf PMU code in `perfmon.c`.

## Integration Points
Included by Intel IOMMU initialization/teardown code to allocate and register hardware performance counters only when supported.

## Risks
The bit shifts encode hardware ABI. Wrong filter/event extraction would expose incorrect sysfs formats or program counters incorrectly. Stub behavior returns success for allocation in disabled builds, so callers must not infer hardware support from that alone.

## Test/Build Signals
Compile with `CONFIG_INTEL_IOMMU_PERF_EVENTS` enabled and disabled. Runtime signals are visible PMU format/events sysfs attributes and functional `perf stat` counter reads.
