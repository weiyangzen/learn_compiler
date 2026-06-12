# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.h

## Purpose
This header defines JPEG v4.0.3 internal ring-command offsets, RAS sub-block identifiers, the IP block descriptor, and exported v4.0.3 command emitters. It is used by the v4.0.3 implementation and by later generations that reuse the v4.0.3 packet format.

## Important APIs/Data Structures
- `regUVD_*_INTERNAL_OFFSET` constants define PACKETJ-visible internal offsets for GPCOM, JRBC, IB, VMID, status, pitch, scratch, and MCM address registers.
- `enum amdgpu_jpeg_v4_0_3_sub_block` defines JPEG0/JPEG1 RAS sub-block identifiers.
- `jpeg_v4_0_3_ip_block` exports the v4.0.3 IP descriptor.
- Exported ring helpers cover IB, fence, VM flush, HDP flush, nop, start/end, register write, and register wait operations.

## Control Flow
The header has no runtime logic. Its constants steer packet emission in `jpeg_v4_0_3.c`, and its exported helpers allow `jpeg_v5_0_0.c` to reuse the v4.0.3 command emission path.

## Dependencies
The function declarations require amdgpu ring, job, and IB types. The constants are tied to the VCN/JPEG 4.0.3 register map and PACKETJ command encoding.

## Integration Points
The v4.0.3 `.c` file implements the declarations. v5.0.0 includes this header and binds several helpers into its ring function table, making this header a cross-generation command-emission contract.

## Risks
The exported offsets and helper semantics are hardware-specific. Reusing them on a generation with changed internal offsets will emit invalid commands. The HDP flush helper is intentionally a no-op for RRMT-related reasons, which callers must understand when relying on ring-level HDP flushing.

## Test/Build Signals
Build success confirms all declared helpers are implemented. Runtime evidence comes from v4.0.3 and v5.0.0 ring tests, IB tests, VM flushes, fence completion, and RAS poison checks using the declared sub-block enum.
