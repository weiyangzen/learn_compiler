# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v3_0.h

## Purpose
This header exposes the VCE 3.x IP block descriptors implemented by `vce_v3_0.c`.

## Important APIs and Data Structures
- `extern const struct amdgpu_ip_block_version vce_v3_0_ip_block;`
- `extern const struct amdgpu_ip_block_version vce_v3_1_ip_block;`
- `extern const struct amdgpu_ip_block_version vce_v3_4_ip_block;`
- `__VCE_V3_0_H__` is the include guard.

## Control Flow
There is no executable control flow. The header provides declarations so ASIC setup code can select the needed VCE 3.x descriptor.

## Dependencies
The `struct amdgpu_ip_block_version` type must be available from prior AMDGPU includes.

## Integration Points
Device initialization code can bind VCE 3.0, 3.1, or 3.4 support while all three descriptors share the implementation in `vce_v3_0.c`.

## Risks
- Include-order dependency.
- Shared implementation means generation differences must be handled by runtime ASIC, firmware, and harvest checks.

## Test and Build Signals
Successful compile/link validates all three descriptor symbols. Runtime validation is through the selected VCE 3.x block's firmware boot and ring tests.
