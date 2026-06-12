# Research: sources/linux/drivers/iommu/intel/perf.h

## Purpose
Declares Intel DMAR latency statistic types and public helpers, with no-op stubs when latency performance tracking is disabled.

## Important APIs/Data Structures
Defines `enum latency_type`, `enum latency_count`, and `struct latency_statistic`. Declares `dmar_latency_enable()`, `dmar_latency_disable()`, `dmar_latency_enabled()`, `dmar_latency_update()`, and `dmar_latency_snapshot()` under `CONFIG_DMAR_PERF`.

## Control Flow
The enabled configuration routes calls to `perf.c`; the disabled configuration returns `-EINVAL` for enable, `false` for enabled, and no-ops for update/disable/snapshot.

## Dependencies
Requires `struct intel_iommu` from Intel IOMMU internals and common kernel scalar types. The stubs allow callers to compile independent of `CONFIG_DMAR_PERF`.

## Integration Points
Included by Intel IOMMU paths that may record invalidation or PRQ latency without having to guard every call site with preprocessor conditionals.

## Risks
Enum/reporting consistency matters because arrays in `perf.c` are indexed by `enum latency_type`. In this subset, `perf.c` lists a fourth display name while the enum ends at `DMAR_LATENCY_NUM` after three tracked types.

## Test/Build Signals
Compile both with and without `CONFIG_DMAR_PERF`. Runtime validation is that disabled builds optimize to stubs and enabled builds produce coherent snapshots.
