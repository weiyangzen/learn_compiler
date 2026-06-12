# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_sw_ring.h

## Purpose
This header declares the shared VCN decode software-ring emitters implemented in `vcn_sw_ring.c` and defines the frame-size budget needed by ring function tables that use those emitters.

## Important APIs/data structures
- `VCN_SW_RING_EMIT_FRAME_SIZE` accounts for a VM flush, two fence emissions, and an end packet in software-ring command dwords.
- Prototypes cover fence emission, ring end insertion, IB emission, register wait, VM flush, and register write for decode software rings.

## Control flow
The header has no runtime control flow. It provides compile-time declarations so other VCN implementations can bind these helpers into `struct amdgpu_ring_funcs`.

## Dependencies
The prototypes use `struct amdgpu_ring`, `struct amdgpu_job`, `struct amdgpu_ib`, `u64`, and `uint32_t`, but the header does not include their definitions directly. Consumers must include it in an AMDGPU context that already provides those types.

## Integration points
This header is the public contract between generation-specific VCN ring setup code and the shared software-ring command emitters. `VCN_SW_RING_EMIT_FRAME_SIZE` is especially important for scheduler/ring allocation sizing because it must match the dword counts emitted by the C implementation.

## Risks
The frame-size macro can become stale if packet emitters change without updating the budget. The header also relies on include ordering for AMDGPU types. Any new consumer must ensure its firmware command parser uses the same `VCN_DEC_SW_CMD_*` packet layout.

## Test/build signals
Compile-time use validates prototype/type visibility. Runtime validation comes indirectly from ring frame allocation, VM flush, IB, and fence tests on rings wired to these helpers.
