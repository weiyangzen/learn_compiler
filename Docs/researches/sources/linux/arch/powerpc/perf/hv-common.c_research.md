# Research: sources/linux/arch/powerpc/perf/hv-common.c

## Purpose
Provides a small shared helper for querying hypervisor performance capabilities. It is used by hypervisor-backed PMUs to discover feature bits such as privileged-collection permission and expanded/GA/LAB capability flags.

## Important APIs/data structures
- `hv_perf_caps_get(struct hv_perf_caps *caps)`: submits `H_GET_PERF_COUNTER_INFO` for `HV_GPCI_system_performance_capabilities` and fills a compact capability struct.
- Local packed request/response wrapper `struct p` combines `hv_get_perf_counter_info_params` and `hv_gpci_system_performance_capabilities`.

## Control flow
- The function initializes a request for system performance capabilities with `starting_index = -1`.
- It performs the hypervisor call with `plpar_hcall_norets()`.
- On success it copies the returned version and capability bits into `struct hv_perf_caps`; on failure it returns the raw hypervisor error code.

## Dependencies
- Depends on hypervisor call support (`plpar_hcall_norets`, `H_GET_PERF_COUNTER_INFO`) and GPCI request/response structure definitions from `hv-gpci.h`.
- Uses `virt_to_phys()` because the hypervisor call consumes physical addresses.

## Integration points
- Called by `hv-24x7.c` during initialization and event validation to enforce permission rules.
- Shared helper status suggests other hypervisor perf components can reuse the same capability query path.

## Risks
- Capability interpretation is only as accurate as the hypervisor contract; stale or changed bit definitions would affect access control.
- Because it returns raw hypervisor status on failure, callers must normalize those errors appropriately for perf APIs.

## Test/build signals
- Small helper file with no registration logic; its value is in centralizing capability-query behavior across hypervisor PMUs.
- The packed/aligned request wrapper shows sensitivity to hcall memory layout requirements.
