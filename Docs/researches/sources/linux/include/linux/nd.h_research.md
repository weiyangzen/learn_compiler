# Research: sources/linux/include/linux/nd.h

## Purpose
This header defines core in-kernel NVDIMM bus and namespace interfaces. It covers namespace device structures, claim classes, NVDIMM events, perf PMU integration, raw byte I/O helpers, and driver registration helpers.

## Important APIs/Data Structures
- `enum nvdimm_event` defines poison and region revalidation events.
- `enum nvdimm_claim_class` identifies namespace ownership classes such as BTT, PFN, DAX, and unknown.
- `struct nvdimm_pmu` stores PMU registration state, target device, CPU selection, hotplug linkage, and architecture cpumask.
- `struct nd_device_driver` wraps `struct device_driver` with NVDIMM-specific `probe`, `remove`, `shutdown`, and `notify` callbacks.
- `struct nd_namespace_common` is the shared namespace core with raw-claim state and an `rw_bytes` callback.
- `struct nd_namespace_io` and `struct nd_namespace_pmem` describe memory-backed namespace ranges and PMEM namespace metadata.
- `nvdimm_read_bytes()` and `nvdimm_write_bytes()` call the namespace `rw_bytes` method with `READ` or `WRITE`.

## Control Flow
NVDIMM drivers register through `nd_driver_register()`/`module_nd_driver()`, then receive device-model callbacks and event notifications. Namespace users convert device pointers with `to_ndns()`, `to_nd_namespace_io()`, or `to_nd_namespace_pmem()`. Byte I/O flows through the namespace-provided `rw_bytes` callback. PMU registration compiles to real functions only when `CONFIG_PERF_EVENTS` is enabled; otherwise registration returns `-ENXIO`.

## Dependencies
The header depends on filesystem, ndctl, device, badblocks, and perf event headers. It also references platform devices, modules, resources, UUIDs, and cpumasks.

## Integration Points
It integrates the libnvdimm bus with device drivers, namespace block/DAX personalities, badblock tracking, perf counters, CPU hotplug, and region event notification.

## Risks
Namespace claim state must be respected to avoid multiple personalities writing the same media. Raw byte writes may return before data is truly persistent depending on namespace implementation. PMU support is configuration-dependent, and users must handle `-ENXIO`.

## Test/Build Signals
Build coverage should include perf-enabled and perf-disabled configurations. Runtime signals include driver registration/probe/remove, namespace byte read/write, badblock handling, claim-class enforcement, region/poison notifications, and PMU registration plus CPU hotplug behavior.
