# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_vi.c

## Purpose
This file provides VI/CIK-compatible PM4 packet builders for KFD hardware scheduler operations. It converts generic packet-manager requests into VI MES packet structures for setting resources, mapping processes and queues, unmapping queues, querying status fences, running runlists, and emitting a VI release-mem packet.

## Important APIs/Data Structures
- `pm_build_pm4_header()` builds a type-3 PM4 header from an opcode and packet byte size. It is shared with newer packet managers through `kfd_priv.h`.
- `pm_map_process_vi()` fills `struct pm4_mes_map_process` from `qcm_process_device`.
- `pm_runlist_vi()`, `pm_set_resources_vi()`, `pm_map_queues_vi()`, `pm_unmap_queues_vi()`, and `pm_query_status_vi()` implement VI packet construction.
- `pm_release_mem_vi()` builds `struct pm4_mec_release_mem` for cache flush/end-of-pipe signaling.
- `kfd_vi_pm_funcs` exports the VI function table and packet sizes to the generic packet manager.

## Control Flow
Generic packet-manager send paths call these functions via `kfd_vi_pm_funcs`. Each builder zeroes its target packet, writes a PM4 type-3 header, and fills hardware-defined bitfields. Process packets contain PASID, DIQ/debug flag, quantum, page-table base, GDS/GWS/OAC allocations, number of queues, shared-memory aperture registers, hidden private base, and GDS context address. Runlist packets point at the generated runlist IB and cap concurrent processes by DQM process count and `max_proc_per_quantum`.

Queue mapping defaults to compute queues and HWS-selected queue slots, switches to static compute packet type for debug/static mappings, and maps SDMA queues to SDMA0/SDMA1 engine selects. Unmap packets support PASID-filtered, all-queues, and dynamic-only queue selections, with reset-vs-preempt action selected by the caller. Query-status writes a fence value to a GPU address after write acknowledgment. Release-mem emits cache flush/invalidate and interrupt-after-write-confirm semantics.

## Dependencies
The file includes `kfd_kernel_queue.h`, `kfd_device_queue_manager.h`, `kfd_pm4_headers_vi.h`, and `kfd_pm4_opcodes.h`. It relies on `packet_manager`, `qcm_process_device`, `queue`, `scheduling_resources`, and unmap filter definitions from the included KFD headers. The PM4 opcodes and packet layouts must match VI firmware expectations.

## Integration Points
`pm_init()` selects `kfd_vi_pm_funcs` for CIK and VI ASICs, including Kaveri, Hawaii, Carrizo, Tonga, Fiji, Polaris, and VegaM. DQM uses these builders through generic packet-manager functions. `pm_build_pm4_header()` is also used by `kfd_packet_manager_v9.c`, making this file the current implementation site for a helper declared in `kfd_priv.h`.

## Risks
The code assumes VI-era queue and doorbell field widths. SDMA mapping only handles two legacy SDMA engine selects and is not suitable for later extended SDMA topologies. Packet header count calculation depends on packet sizes being byte counts divisible by 4 and matching firmware definitions. Unsupported queue or unmap filter types produce warnings and `-EINVAL`, so callers must sanitize queue types before submission. Release-mem semantics are VI-specific and absent from newer vtables.

## Test/Build Signals
Build signals include successful compilation against VI PM4 header bitfields and no duplicate `PM4_MES_TYPE_3_HEADER` conflicts. Runtime signals include set-resources, runlist, map/unmap, and query-status fence completion on VI/CIK scheduler-enabled devices. SDMA and compute queue mapping should both be tested. Debug/static queue mapping, dynamic-only unmap, PASID unmap, and release-mem packet consumers are useful targeted tests.
