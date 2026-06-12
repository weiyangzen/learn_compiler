# Research: sources/linux/drivers/iommu/intel/perf.c

## Purpose
Implements lightweight latency statistics for selected Intel DMAR operations, tracking distribution buckets, min/max, sum, and sample counts for debug/performance reporting.

## Important APIs/Data Structures
Provides `dmar_latency_enabled()`, `dmar_latency_enable()`, `dmar_latency_disable()`, `dmar_latency_update()`, and `dmar_latency_snapshot()`. Uses `struct latency_statistic`, `enum latency_type`, and `enum latency_count` from `perf.h`, stored in `intel_iommu::perf_statistic`.

## Control Flow
Enable lazily allocates a per-IOMMU array and initializes the selected type with `COUNTS_MIN = UINT_MAX`. Update checks enablement, buckets the nanosecond latency into ranges from under 0.1us to 10ms-plus, updates min/max/sum, and increments samples under `latency_lock`. Snapshot prints a tabular text view and converts min/max/average from ns to us.

## Dependencies
Depends on Intel IOMMU state in `iommu.h`, spinlocks, allocation helpers/macros, and the public latency definitions in `perf.h`.

## Integration Points
Used by Intel IOMMU invalidation and PRQ paths when `CONFIG_DMAR_PERF` is enabled. Snapshot output is intended for debug or diagnostic consumers that pass a buffer.

## Risks
A single global spinlock serializes all IOMMU latency stats. `dmar_latency_disable()` clears `sizeof(*lstat) * DMAR_LATENCY_NUM` starting at one type entry, which appears broader than disabling a single type and could overrun if `type` is not zero. The header's enum has three types but this file's `latency_type_names` includes `svm_prq`, suggesting a mismatch in this subset.

## Test/Build Signals
Build gated by `CONFIG_DMAR_PERF`; otherwise `perf.h` stubs are used. Runtime signals are nonzero histogram buckets and sane min/max/average after invalidation activity.
