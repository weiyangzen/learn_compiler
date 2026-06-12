# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.h

## Purpose
This header declares VCN 5.0.1-specific register constants, RAS sub-block IDs, and the external IP block descriptor. It supports the VCN 5.0.1 implementation's RRMT and poison-status code.

## Important APIs/Data Structures
The public symbol is `extern const struct amdgpu_ip_block_version vcn_v5_0_1_ip_block`. The header defines `regVCN_RRMT_CNTL` and `regVCN_RRMT_CNTL_BASE_IDX`, plus `enum amdgpu_vcn_v5_0_1_sub_block` with `AMDGPU_VCN_V5_0_1_VCPU_VCODEC` and `AMDGPU_VCN_V5_0_1_MAX_SUB_BLOCK`.

## Control Flow
There is no executable control flow. It is a declaration and constant header.

## Dependencies
The extern type depends on `struct amdgpu_ip_block_version` being known to including files. The register offset constants are used with SOC15 register macros in the implementation.

## Integration Points
`vcn_v5_0_1.c` uses the RRMT constant during hardware init and the sub-block enum during poison-status queries. Other AMDGPU IP registration code can reference `vcn_v5_0_1_ip_block`.

## Risks
The include guard uses lowercase `v` in the macro name, unlike some sibling headers; changing it would be churn but not functional. The hard-coded RRMT register offset must stay aligned with the generated/register specification for this revision.

## Test/Build Signals
Compilation of VCN 5.0.1 is the main signal: `regVCN_RRMT_CNTL` must be usable with `RREG32_SOC15`, and the linker must resolve `vcn_v5_0_1_ip_block`.
