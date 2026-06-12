# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.h

## Purpose
This header exposes the VCN 2.5 and VCN 2.6 IP block descriptors and defines the VCN 2.6 RAS sub-block enumeration used by poison-status queries.

## Important APIs/data structures
- `enum amdgpu_vcn_v2_6_sub_block` currently defines `AMDGPU_VCN_V2_6_VCPU_VCODEC` and `AMDGPU_VCN_V2_6_MAX_SUB_BLOCK`.
- `vcn_v2_5_ip_block` declares the VCN 2.5 IP descriptor.
- `vcn_v2_6_ip_block` declares the VCN 2.6 IP descriptor, which shares most implementation with VCN 2.5 but enables RAS-specific behavior in the C file.

## Control flow
The header has no executable control flow. The enum bounds drive loops in the VCN 2.6 poison query implementation, and the exported descriptors are used by IP registration code.

## Dependencies
The IP block declarations require `struct amdgpu_ip_block_version` to be declared by the including context. No AMDGPU headers are included directly here.

## Integration points
`vcn_v2_5.c` includes this header for the enum and provides the declared IP block definitions. Other AMDGPU IP table code can include it to select VCN 2.5 or VCN 2.6 support.

## Risks
The enum is part of the RAS query loop contract; adding a sub-block requires updating `vcn_v2_6_query_poison_by_instance` to avoid silent no-op coverage. As with similar AMDGPU generation headers, include-order dependence exists for the IP block type.

## Test/build signals
Compile success validates descriptor definitions in `vcn_v2_5.c`. Runtime RAS testing should confirm that every enum value below `AMDGPU_VCN_V2_6_MAX_SUB_BLOCK` maps to an intentional poison-status query.
