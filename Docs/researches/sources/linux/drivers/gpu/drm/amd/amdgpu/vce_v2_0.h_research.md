# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v2_0.h

## Purpose
This header exposes the VCE 2.0 IP block descriptor.

## Important APIs and Data Structures
- `extern const struct amdgpu_ip_block_version vce_v2_0_ip_block;` is the only API.
- `__VCE_V2_0_H__` is the include guard.

## Control Flow
No runtime flow exists. Inclusion makes the VCE 2.0 descriptor available to IP block selection code.

## Dependencies
It depends on prior declaration of `struct amdgpu_ip_block_version`.

## Integration Points
AMDGPU ASIC tables or switch logic use this header to bind VCE 2.0 support.

## Risks
- Include-order dependency.
- The one-symbol header cannot express per-ASIC behavioral variations; those live in `vce_v2_0.c`.

## Test and Build Signals
Compilation and linking validate the descriptor. Runtime validation is via VCE 2.0 lifecycle and ring tests.
