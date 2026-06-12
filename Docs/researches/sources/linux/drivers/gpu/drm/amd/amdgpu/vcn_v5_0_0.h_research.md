# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_0.h

## Purpose
This header publishes VCN 5.0.0 address constants and the `vcn_v5_0_0_ip_block` extern declaration. It gives VCN 5 implementation files a shared set of SOC/IP base offsets.

## Important APIs/Data Structures
The public symbol is `extern const struct amdgpu_ip_block_version vcn_v5_0_0_ip_block`. Constants define SOC addresses for VCN0 and VCN1 video/AON apertures (`VCN_VID_SOC_ADDRESS`, `VCN_AON_SOC_ADDRESS`, `VCN1_VID_SOC_ADDRESS`, `VCN1_AON_SOC_ADDRESS`) and IP-relative addresses (`VCN_VID_IP_ADDRESS`, `VCN_AON_IP_ADDRESS`).

## Control Flow
There is no executable control flow. The header only supplies constants and an extern declaration.

## Dependencies
Consumers need the AMDGPU IP block type definition available before using the extern. The constants are raw numeric offsets and do not depend on helper macros.

## Integration Points
VCN 5.0 implementation files include this header when computing VCN video/AON base translations or when exposing the IP block to the AMDGPU device initialization path.

## Risks
The address constants are hardware contract values; using them with the wrong IP revision would misprogram register aperture calculations. The header does not self-include AMDGPU type definitions, so include order must remain correct in consumers.

## Test/Build Signals
Build succeeds when `vcn_v5_0_0_ip_block` is defined by the matching C file and all consumers include AMDGPU core definitions before relying on the extern type. Runtime validation is indirect through successful VCN register access and firmware boot.
