# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.h

## Purpose
This header exposes all UVD 6.x IP block descriptors implemented by `uvd_v6_0.c`.

## Important APIs and Data Structures
- `extern const struct amdgpu_ip_block_version uvd_v6_0_ip_block;`
- `extern const struct amdgpu_ip_block_version uvd_v6_2_ip_block;`
- `extern const struct amdgpu_ip_block_version uvd_v6_3_ip_block;`
- `__UVD_V6_0_H__` is the include guard.

## Control Flow
No runtime control flow exists. The header only declares descriptors for use in device/IP selection tables.

## Dependencies
The header assumes `struct amdgpu_ip_block_version` has already been declared by AMDGPU core headers.

## Integration Points
ASIC initialization can select UVD 6.0, 6.2, or 6.3 while all variants share the implementation callback table in `uvd_v6_0.c`.

## Risks
- Include-order dependency.
- All declared versions reuse one implementation; behavior differences must be represented by runtime ASIC/firmware checks rather than separate APIs.

## Test and Build Signals
Compilation and linkage prove the three descriptors exist. Runtime validation occurs through the selected descriptor's UVD init and ring tests.
