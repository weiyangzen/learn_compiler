# Research: sources/linux/arch/powerpc/perf/hv-gpci.c

## Purpose
This file implements the `hv_gpci` perf PMU for Power hypervisor-provided counters exposed through the `H_GET_PERF_COUNTER_INFO` hypercall. It turns raw hypervisor request encodings into a perf-visible PMU, adds sysfs format/event metadata, and exposes extra `interface/` files for topology and affinity-domain dumps on newer systems.

## Important APIs/data structures
- `single_gpci_request()` and `systeminfo_gpci_request()` are the core hypercall wrappers. They fill a per-CPU `struct hv_gpci_request_buffer`, invoke `plpar_hcall_norets(H_GET_PERF_COUNTER_INFO, ...)`, and decode returned bytes.
- `DEFINE_PER_CPU(char, hv_gpci_reqb[HGPCI_REQ_BUFFER_SIZE])` provides the aligned request/response buffer used for all hypervisor transactions.
- `h_gpci_pmu` is the exported `struct pmu`, with `event_init`, `add`, `start`, `stop`, and `read` handlers wired to hypervisor reads instead of interrupt-driven sampling.
- `format_group`, `event_group`, `interface_group`, and `cpumask_attr_group` define the PMU sysfs surface. `event_group.attrs` is selected dynamically based on the hypervisor-supported counter-info version.
- `hv_gpci_cpumask` tracks the single CPU that owns the PMU context for perf scheduling purposes.

## Control flow
- Init starts in `hv_gpci_init()`. It verifies LPAR firmware support, queries capabilities with `hv_perf_caps_get()`, registers CPU hotplug callbacks, probes the supported counter-info version with request `0x10`, selects either `hv_gpci_event_attrs` or `hv_gpci_event_attrs_v6`, then registers the PMU.
- On Power10 and later, `add_sysinfo_interface_files()` populates placeholder slots in `interface_attrs` with dynamically created sysfs attributes for processor topology/configuration and affinity-domain queries.
- Perf event setup flows through `h_gpci_event_init()`. It rejects non-matching PMU types, branch-stack use, `config2`, invalid lengths, and out-of-bounds offsets, then performs a trial hypercall via `single_gpci_request()` to validate the requested record slice.
- Runtime counting is polling-based. `h_gpci_event_start()` snapshots the current value, `h_gpci_event_update()` re-reads the requested bytes and accumulates a delta into `event->count`, and `h_gpci_event_stop()` just forces one last update.
- System information readers such as `processor_bus_topology_show()`, `processor_config_show()`, and the affinity-domain helpers repeatedly issue hypercalls when the firmware returns `H_PARAMETER`/buffer-too-small, using the last returned element to compute the next `starting_index` or `secondary_index`.

## Dependencies
- Linux perf core via `linux/perf_event.h` and `perf_pmu_register()`.
- Power firmware/hypervisor interfaces via `asm/firmware.h`, `asm/hvcall.h`, and helpers from `hv-common.h`.
- Generated request/event metadata from `hv-gpci.h`, which in turn includes `req-gen/perf.h`.
- CPU hotplug and CPU mask helpers for choosing a single online PMU CPU.

## Integration points
- Registers a named PMU `hv_gpci` that userspace can access with raw request fields encoded in `config`/`config1`.
- Depends on the generated event tables from `hv-gpci.h` to populate the `events/` sysfs directory.
- Exposes `interface/` sysfs files whose contents are raw hex dumps of hypervisor topology/configuration records, extending the PMU beyond normal perf counting.
- Uses the global perf PMU registration path rather than the architecture-specific `register_power_pmu()` flow used by on-core PMUs.

## Risks
- The code assumes the hypervisor response layout matches the request type exactly; malformed or changed firmware payloads would produce incorrect byte slicing or index continuation.
- Many sysfs readers append variable-length hex output into a single page buffer and fail with `-EFBIG` when the data exceeds `PAGE_SIZE`, which can truncate visibility on large systems.
- Event validation relies on a live probe hypercall in `event_init`, so transient firmware failures become user-visible event creation failures.
- Counter reads are purely polled; there is no interrupt/sampling path, and delta accounting depends on monotonic counter semantics from the hypervisor.

## Test/build signals
- Build signals: `device_initcall(hv_gpci_init)`, generated event/format macros from `req-gen/perf.h`, and explicit use of `PERF_PMU_CAP_NO_INTERRUPT`/`PERF_PMU_CAP_NO_EXCLUDE`.
- Runtime signals: successful `hv_perf_caps_get()`, successful `H_GET_PERF_COUNTER_INFO` probes, and sysfs creation for `format`, `events`, `interface`, and `cpumask`.
- Failure signals include `-ENODEV` on non-LPAR systems, `-EPERM` when the partition lacks performance-information authority, and debug logs for failed hypercalls or oversized system-information output.
