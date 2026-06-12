# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.h

## Purpose

This header exposes the public interface for the AMDGPU VCN 4.0.3 implementation. It declares the IP block descriptor, RAS sub-block IDs, and VCN 4.0.3-specific ring emission helpers used outside `vcn_v4_0_3.c`.

## Important APIs/data structures

- `enum amdgpu_vcn_v4_0_3_sub_block` defines `AMDGPU_VCN_V4_0_3_VCPU_VCODEC` and `AMDGPU_VCN_V4_0_3_MAX_SUB_BLOCK` for RAS poison-status iteration.
- `extern const struct amdgpu_ip_block_version vcn_v4_0_3_ip_block;` exposes the VCN 4.0.3 lifecycle descriptor.
- `vcn_v4_0_3_enc_ring_emit_reg_wait()` emits a VCN encode-ring register wait packet.
- `vcn_v4_0_3_enc_ring_emit_wreg()` emits a VCN encode-ring register write packet.
- `vcn_v4_0_3_enc_ring_emit_vm_flush()` emits a VM/TLB flush sequence for the VCN ring.
- `vcn_v4_0_3_ring_emit_hdp_flush()` is the VCN 4.0.3 HDP flush hook, implemented as a no-op workaround in the C file.

## Control flow

The header has no direct runtime control flow. Its declarations let other code bind to the VCN 4.0.3 IP descriptor and call ring emission helpers. At runtime, those helpers write commands into an `amdgpu_ring`, with the C implementation applying RRMT-related register-offset normalization where required.

## Dependencies

The prototypes require `struct amdgpu_ring` and fixed-width integer types such as `uint32_t` and `uint64_t` to be available from the including context. The IP descriptor declaration requires `struct amdgpu_ip_block_version` visibility.

## Integration points

- The IP descriptor integrates VCN 4.0.3 into AMDGPU IP registration and lifecycle dispatch.
- The sub-block enum integrates with RAS poison-status query logic in `vcn_v4_0_3.c`.
- The ring helper declarations allow VCN 4.0.3-specific command emission to be referenced from ring function tables or nearby VCN/JPEG code without exposing the rest of the implementation.

## Risks

- Any signature mismatch between these declarations and the C definitions will break compilation or linking.
- The exported register emission helpers encode VCN 4.0.3-specific RRMT assumptions; using them for another VCN generation would be unsafe unless the register offset behavior matches.
- The no-op HDP flush helper is intentional for this generation, but callers must not assume it performs a hardware flush.

## Test/build signals

- Build success confirms the exported helper definitions in `vcn_v4_0_3.c` match the header.
- Runtime VM flush and register wait/write tests on VCN 4.0.3 exercise the helper declarations indirectly through the unified ring function table.
- RAS poison-status tests should exercise the enum bounds declared here.
