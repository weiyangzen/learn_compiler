# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v1_0.h

## Purpose
This header publishes the VCE 1.0 IP block descriptor.

## Important APIs and Data Structures
- `extern const struct amdgpu_ip_block_version vce_v1_0_ip_block;` is the exported declaration.
- `__VCE_V1_0_H__` is the include guard.

## Control Flow
There is no runtime control flow. The header enables other AMDGPU files to reference the descriptor defined in `vce_v1_0.c`.

## Dependencies
The declaration assumes the AMDGPU IP block version type is already visible.

## Integration Points
ASIC setup code includes this header to add VCE 1.0 to an IP block list.

## Risks
- Include-order dependency on AMDGPU core type declarations.
- The header provides no behavioral knobs; all hardware-specific policy is in the C file.

## Test and Build Signals
Build/link success proves the descriptor is declared and defined consistently. Runtime signals come from VCE 1.0 initialization and ring tests.
