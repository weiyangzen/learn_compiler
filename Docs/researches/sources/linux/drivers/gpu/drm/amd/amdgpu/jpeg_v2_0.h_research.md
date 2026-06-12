# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.h

## Purpose
This header exposes JPEG v2.0 internal register offsets, the shared PACKETJ ring emitter API, and the JPEG v2.0 IP block descriptor. It is both the v2.0 public contract and a compatibility layer reused by later JPEG generation implementations.

## Important APIs/Data Structures
- `mmUVD_*_INTERNAL_OFFSET` constants identify internal register offsets used inside PACKETJ command streams.
- `JRBC_DEC_EXTERNAL_REG_WRITE_ADDR` defines the external register write address packet target.
- The exported ring helpers cover start/end packets, fence emission, IB emission, register waits, VM flush, register writes, and no-op padding.
- `jpeg_v2_0_ip_block` is the exported `struct amdgpu_ip_block_version` for JPEG v2.0.

## Control Flow
The header has no runtime control flow, but its function declarations are used to bind ring function tables in multiple `.c` files. A generation-specific ring table can select these helpers directly when its packet/register layout is compatible.

## Dependencies
The declarations require amdgpu core types such as `struct amdgpu_ring`, `struct amdgpu_job`, and `struct amdgpu_ib`. The constants are tied to VCN/JPEG 2.0 register layout and PACKETJ encoding.

## Integration Points
`jpeg_v2_0.c` implements all declared helpers. Later generation source files include this header to reuse the command emission path while customizing lifecycle, register names, power management, and interrupt routing.

## Risks
Because this header exports raw internal offsets, any consumer using it with incompatible hardware can generate incorrect ring commands. Changes to emitted packet sizes must be reflected in every ring function table that uses these helpers.

## Test/Build Signals
Build success confirms that all declared emitters are implemented and visible to consumers. Runtime signals are cross-generation: JPEG ring tests and IB tests should pass on v2.0 and on later generations that reuse these helpers.
