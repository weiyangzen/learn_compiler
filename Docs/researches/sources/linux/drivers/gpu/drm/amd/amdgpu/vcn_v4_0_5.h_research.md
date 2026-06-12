# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.h

## Purpose
This header declares the public VCN 4.0.5 IP block symbol and the local RAS/poison sub-block enumeration used by the matching implementation. It is the include boundary for registering VCN 4.0.5 with the AMDGPU IP block framework.

## Important APIs/Data Structures
The main API is `extern const struct amdgpu_ip_block_version vcn_v4_0_5_ip_block`. The header also defines `enum amdgpu_vcn_v4_0_5_sub_block` with `AMDGPU_VCN_V4_0_5_VCPU_VCODEC` and `AMDGPU_VCN_V4_0_5_MAX_SUB_BLOCK`, giving a stable identifier for the VCPU/VCODEC sub-block.

## Control Flow
This file has no executable control flow. It provides declarations consumed by C files that need to reference the VCN 4.0.5 IP block or sub-block IDs.

## Dependencies
The header relies on the AMDGPU core type `struct amdgpu_ip_block_version` being visible to files that include it. It does not include AMDGPU headers itself, so include ordering is expected to come from the including translation unit.

## Integration Points
The IP discovery or static IP block table can reference `vcn_v4_0_5_ip_block`. The sub-block enum can be used by RAS or poison-status code to select VCN-local hardware status.

## Risks
Because the header only declares the extern symbol, mismatches with the implementation's major/minor/rev values would only be caught at review or runtime behavior level. The lowercase/uppercase include guard is conventional here but should remain stable to avoid duplicate include issues.

## Test/Build Signals
Build signals are simple: consumers must compile with a visible definition of `struct amdgpu_ip_block_version`, and the linker must find `vcn_v4_0_5_ip_block` from `vcn_v4_0_5.c`.
