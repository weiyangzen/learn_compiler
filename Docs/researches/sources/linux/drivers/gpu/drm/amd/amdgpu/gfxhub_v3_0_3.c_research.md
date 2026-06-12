# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c

## Purpose
This file implements a GFXHUB v3.0.3 variant for GC 11.0.3 register layouts. It mirrors the v3.0 VM hub responsibilities while using the v3.0.3 register headers and local defaults.

## Important APIs/data structures
The exported object is `gfxhub_v3_0_3_funcs`. Internal helpers build invalidation requests, print L2 protection fault status, program VMID page-table registers, configure apertures, TLB, L2 cache, context0, VMID1-15, invalidation ranges, and fault defaults. It fills `adev->vmhub[AMDGPU_GFXHUB(0)]` with register addresses and `gfxhub_v3_0_3_vmhub_funcs`.

## Control flow
Initialization records VM hub register offsets and distance constants from GC 11.0.3 registers. GART enable follows the standard sequence: GART aperture, system aperture, L1 TLB, L2 cache, system domain, identity aperture disable, VMID config, and invalidation programming. Unlike v3.0, this variant's GART enable does not show the extra framebuffer base/top write in the visible function body. Disable clears contexts and disables cache/TLB controls. Fault-default control toggles all L2 default-fault categories and sets crash-on-retry/no-retry when defaults are disabled.

## Dependencies
The file depends on `amdgpu.h`, `gfxhub_v3_0_3.h`, GC 11.0.3 offset/mask headers, `navi10_enum.h`, and `soc15_common.h`. It defines local defaults for `regGCVM_L2_CNTL3_DEFAULT`, `regGCVM_L2_CNTL4_DEFAULT`, and `regGCVM_L2_CNTL5_DEFAULT`.

## Integration points
`gmc_v11_0.c` can choose this table for GC versions with the 11.0.3 register map. GMC TLB invalidation, fault handling, and GART lifecycle use the `amdgpu_vmhub` data populated here.

## Risks
The implementation is register-map-specific. Differences from v3.0, including local default constants and the absence of visible framebuffer location writes during GART enable, need to match the target ASIC. Fault policy is controlled by `amdgpu_noretry` and protection-fault bits, so wrong defaults can change recovery behavior.

## Test/build signals
Build coverage validates GC 11.0.3 register names. Runtime signals include successful GART enable, correct fault-status decode, acknowledged VM invalidations, and clean operation on hardware selected for this variant.
