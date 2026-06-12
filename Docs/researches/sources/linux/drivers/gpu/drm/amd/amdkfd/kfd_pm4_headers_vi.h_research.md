# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_vi.h

## Purpose
This header defines VI/CIK MES and MEC PM4 packet layouts used by the VI packet manager. It captures the hardware ABI for resource programming, runlist submission, process mapping, queue mapping/unmapping, status fences, and release-mem signaling on VI-era scheduler firmware.

## Important APIs/Data Structures
- `union PM4_MES_TYPE_3_HEADER` provides opcode/count/type fields and the `u32All` raw word.
- `struct pm4_mes_set_resources` defines VMID, queue, GWS, OAC, and GDS heap resource programming.
- `struct pm4_mes_runlist` defines runlist IB address, size, chain, valid, and process count fields.
- `struct pm4_mes_map_process` defines PASID, DIQ, page-table base, shared-memory aperture fields, hidden private base, GDS context, GWS/OAC/GDS sizing, and completion signal.
- `struct pm4_mes_map_queues`, `pm4_mes_unmap_queues`, and `pm4_mes_query_status` define queue map/unmap/fence semantics.
- `struct pm4_mec_release_mem` defines VI cache flush/release packet fields.

## Control Flow
There is no executable control flow in the header. `kfd_packet_manager_vi.c` uses these structures by casting packet buffers and filling fields before HIQ submission. The packet-manager vtable uses `sizeof()` of these structures to size HIQ packets and runlist IB entries.

## Dependencies
The header assumes fixed-width integer types from includers and is paired with PM4 opcodes from `kfd_pm4_opcodes.h`. It uses include guards for individual packet structures and common header definitions so related PM4 headers can avoid duplicate type definitions, but that also makes include order important.

## Integration Points
`kfd_packet_manager_vi.c` depends directly on almost every structure in this file. Generic packet-manager runlist sizing relies on the VI vtable packet sizes. Device queue manager operations ultimately submit these packet layouts through the HIQ on VI/CIK ASICs. Release-mem fields integrate with cache flush and interrupt signaling paths.

## Risks
The hardware packet layout is encoded with C bitfields; field order and width must not drift. Several enum and field names contain historical spellings such as `sdmal`, so cleanup must avoid changing ABI meaning. Doorbell offsets are 21-bit in this VI layout, unlike wider AI fields. The duplicate `wptr_addr_hi` declaration visible in the structure is a build-sensitive issue; if this source compiles in the target tree, local preprocessor/include context should be inspected before modifying it. Include guard sharing with AI headers can mask definitions.

## Test/Build Signals
Successful compilation of `kfd_packet_manager_vi.c` is the first signal that packet names and field layouts match users. Runtime signals include VI/CIK set-resources, runlist, queue map/unmap, query-status fence, and release-mem success. Tests should include compute, SDMA0/SDMA1, static/debug queues, dynamic-only unmap, PASID unmap, and oversubscribed runlists on VI-family devices.
