# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c

## Purpose
This file implements the original SOC15-era GFXHUB 1.0 VM/GART setup for GFX9-class hardware. It programs VMID0 and user VM contexts, system/AGP/FB apertures, L1 TLB and L2 cache controls, invalidate ranges, fault defaults, and exposes the `amdgpu_gfxhub_funcs` table.

## Important APIs and Data Structures
- `gfxhub_v1_0_funcs` exports the GFXHUB callback table.
- Helper functions configure page-table base registers, GART aperture, system aperture, TLB, cache, system-domain context, identity aperture, VMID contexts, invalidation engines, and protection fault policy.
- The implementation uses `adev->vmhub[AMDGPU_GFXHUB(0)]` to publish register offsets and context/engine spacing.
- `get_xgmi_info` is delegated through the exported table to the v1.1 helper.

## Control Flow
`gfxhub_v1_0_init` records VM hub offsets for VM context, invalidate engine, and L2 fault registers. `gart_enable` programs VMID0 page-table registers, handles either normal GART aperture or `pdb0_bo`-backed FB translation through GART, sets system aperture/default/fault pages, configures TLB and L2 cache when allowed, enables VMID0, disables identity aperture when allowed, configures VMID1-14 contexts, and initializes invalidation address ranges. `gart_disable` clears contexts, then disables L1/L2 translation unless running as an SR-IOV VF. Fault-default setup updates L2 protection fault behavior and optional crash-on-fault bits.

## Dependencies
The file depends on AMDGPU core structures, `gfxhub_v1_0.h`, `gfxhub_v1_1.h`, GC 9.0 offset/mask/default headers, Vega10 enum values, and SOC15 register helpers. It uses GMC fields for AGP, FB, GART, VMID0 page-table depth/block size, `pdb0_bo`, XGMI CPU connectivity, APU flags, scratch memory, and dummy page addresses.

## Integration Points
The exported function table connects this version-specific register programming to generic GFXHUB and GMC flows. VM hub offset metadata supports generic page-table updates and TLB invalidation. XGMI information is surfaced through the v1.1 helper listed in the function table.

## Risks
This older path carries several hardware-specific branches: SR-IOV restrictions, Raven/Renoir/Green Sardine aperture workaround, `pdb0_bo` FB-through-GART mode, XGMI-to-CPU cache request mode, and Aldebaran retry-fault behavior. The VMID setup block is sensitive to `translate_further`, `num_level`, and block-size adjustments. Any regression in aperture limits can cause VM faults or hangs.

## Test and Build Signals
Build success validates GC 9.0 register/default names and the v1.1 XGMI callback reference. Runtime signals include successful GART enable/disable, correct VMID0 aperture coverage in both normal and `pdb0_bo` modes, no VM fault storm during user VM access, correct behavior in SR-IOV VF mode, and successful XGMI info reporting through the exported function table.
