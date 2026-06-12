# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers.h

## Purpose
This header defines a small set of generic/older PM4 MES packet structures and constants used by KFD packet construction. It supplies the shared type-3 header layout plus early MAP_PROCESS variants and the cache flush event value.

## Important APIs/Data Structures
- `union PM4_MES_TYPE_3_HEADER` describes opcode, count, and type fields for PM4 type-3 packets.
- `struct pm4_map_process` is a compact MAP_PROCESS packet carrying PASID, DIQ enable, process quantum, page table base, shared-memory registers, GDS address, GWS/OAC/GDS sizing, and queue count.
- `struct pm4_map_process_scratch_kv` is a Kaveri scratch/private-memory-oriented MAP_PROCESS variant with hidden private base and completion signal fields.
- `CACHE_FLUSH_AND_INV_TS_EVENT` defines the event type value shared with release-mem packets.

## Control Flow
This header has no executable control flow. Compile-time include guards prevent duplicate definitions when architecture-specific PM4 headers also define `PM4_MES_TYPE_3_HEADER` or MAP_PROCESS packets. Packet builders cast `uint32_t *` buffers to these structures, zero the memory, then fill bitfields and ordinal words before submission.

## Dependencies
The header assumes fixed-width integer types are already available through includers. It is included by packet-manager or related code that also supplies PM4 opcodes and low/high address helpers. Naming differs slightly from the VI/AI headers (`u32all` versus `u32All`), so users must include the packet header matching their builder.

## Integration Points
The structures are part of KFD's PM4 ABI layer and serve as documentation/definitions for MES process mapping on older packet formats. They integrate with the packet-manager family through shared PM4 header concepts and with release-mem users through the cache flush event constant.

## Risks
Bitfield layout is compiler- and ABI-sensitive, but this driver relies on Linux kernel compiler conventions for hardware packet layouts. Duplicate guard names mean include order can decide which shared header union is visible. The file is easy to confuse with `kfd_pm4_headers_vi.h` and `kfd_pm4_headers_ai.h`; using the wrong structure in an ASIC-specific builder would corrupt packet layout. The `completion_signal_hi32` line has unusual indentation only, not behavior.

## Test/Build Signals
Primary validation is successful compilation in configurations that include this header alongside other PM4 headers. Runtime validation is indirect: packet builders using these layouts must produce accepted MAP_PROCESS packets. Static checks should watch for structure size drift and type-3 header field name mismatches when code references `u32all` versus `u32All`.
