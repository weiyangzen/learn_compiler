# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.c

## Purpose

This file implements MMHUB 3.0 support. It programs MMHUB VM/GART state, provides L2 protection fault decoding with MMHUB 3.0 client IDs, exposes FB base and MC FB offset helpers, and manages simplified MM_ATC_L2-based medium-grain clockgating and light sleep.

## Important APIs/Data Structures

- `mmhub_v3_0_funcs` exports `struct amdgpu_mmhub_funcs`, including `get_fb_location` and `get_mc_fb_offset`.
- `mmhub_v3_0_vmhub_funcs` supplies L2 fault logging and invalidation request generation.
- `mmhub_client_ids_v3_0_0` maps protection fault client IDs to names.
- `mmhub_v3_0_init()` initializes VMHUB register offsets, distances, VM fault interrupt masks, reserved CID2 bank-select register offset, context-disable register offset, VMHUB funcs, and client info.

## Control Flow

`mmhub_v3_0_gart_enable()` initializes VMID0 page table base/range, system aperture/default/fault registers, L1 TLB, L2 cache, system domain, identity aperture, VMID1-15 context controls, and invalidation ranges. SR-IOV VFs skip host-owned system aperture, cache, identity aperture, and fault default programming. `gart_disable()` disables 16 VM contexts, L1 TLB advanced model, and L2 cache.

Fault reporting and invalidation request construction mirror the v2.x pattern, adjusted for v3.0 register names. Clockgating only uses `regMM_ATC_L2_MISC_CG`; DAGB-specific controls are present in disabled preprocessor blocks, so reported flags are based on ATC L2 enable and memory light-sleep bits.

## Dependencies

The file depends on MMHUB 3.0 generated register offset/mask headers, SOC15 register access, AMDGPU core GMC/VM state, SR-IOV helpers, fault client-name helpers, and global retry policy via `amdgpu_noretry`.

## Integration Points

The exported function table integrates with GMC/MMHUB setup. VMHUB helpers integrate with generic invalidation and VM fault reporting. `get_fb_location` and `get_mc_fb_offset` are used by memory-controller/GMC setup to derive frame-buffer placement. Client ID registration improves fault diagnostics.

## Risks

The VMID retry policy uses global `amdgpu_noretry` rather than `adev->gmc.noretry`, unlike some earlier versions; changing this could alter fault storm behavior. SR-IOV guards are required because host-owned registers cannot be programmed by guests. Clockgating handling is intentionally narrower than earlier versions due to disabled DAGB code. `gart_disable()` loops over 16 contexts directly rather than `AMDGPU_NUM_VMID`, so assumptions about VMID count are embedded.

## Test/Build Signals

Build success verifies v3.0 register names and function-table fields. Runtime signals include correct FB base/offset readings, useful client names in L2 protection fault logs, successful GART enable/disable, and clockgating flags reflecting `regMM_ATC_L2_MISC_CG`.
