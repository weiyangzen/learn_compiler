# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.h

## Purpose
This header exposes the SOC15 UVD 7.0 IP block descriptor.

## Important APIs and Data Structures
- `extern const struct amdgpu_ip_block_version uvd_v7_0_ip_block;` is the only exported declaration.
- `__UVD_V7_0_H__` is the include guard.

## Control Flow
No executable flow is present. Inclusion allows ASIC setup code to refer to UVD 7.0 support.

## Dependencies
The declaration depends on prior AMDGPU type declarations for `struct amdgpu_ip_block_version`.

## Integration Points
SOC15 initialization code can use `uvd_v7_0_ip_block` to bind the implementation in `uvd_v7_0.c`.

## Risks
- Include-order dependency.
- The header does not distinguish single-instance, dual-instance, SR-IOV, or PSP cases; all of that behavior is runtime logic in the C file.

## Test and Build Signals
Build/link success verifies descriptor availability. Runtime testing is done through UVD 7.0 lifecycle, ring tests, and interrupt handling.
