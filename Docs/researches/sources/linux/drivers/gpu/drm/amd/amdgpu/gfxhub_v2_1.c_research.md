# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c

## Purpose
This file implements GFXHUB v2.1 VM hub support for later GC 10.3 hardware. It is closely related to v2.0 but adds v2.1 register defaults, framebuffer programming during GART enable, UTCL2 harvest handling, mode2 save/restore, and a halt path.

## Important APIs/data structures
The exported object is `gfxhub_v2_1_funcs`. It includes standard GFXHUB callbacks plus `utcl2_harvest`, `mode2_save_regs`, `mode2_restore_regs`, and `halt`. `gfxhub_v2_1_vmhub_funcs` supplies invalidation-request construction and L2 fault-status printing. The implementation uses `adev->vmhub[AMDGPU_GFXHUB(0)]`, many cached `adev->gmc.VM_*` register fields, and graphics configuration fields for shader-array harvest calculations.

## Control flow
Initialization fills VM hub register offsets, distance values, VM fault masks, and function hooks. GART enable writes framebuffer location base/top for selected non-SR-IOV cases, then programs GART, system aperture, TLB, L2, contexts, identity aperture, VMIDs, and invalidation ranges. Disable clears contexts and cache/TLB state. UTCL2 harvest reads efuse and VBIOS shader-array disable masks for specific IP versions, masks them to the real shader-array count, and writes the harvest bypass register. Mode2 save reads VM/L2/context/TLB registers into `adev->gmc`; restore writes them back and reprograms framebuffer location. Halt shrinks VMID ranges and polls `GRBM_STATUS2`.

## Dependencies
The file depends on GC 10.3.0 register offset/mask/default headers, `navi10_enum.h`, `soc15_common.h`, and AMDGPU core state. It uses IP version checks for Yellow Carp-style harvest behavior and SR-IOV checks for PF-owned programming.

## Integration points
`gmc_v10_0.c` selects this table for GC 10.3 variants. GMC hardware init calls the optional `utcl2_harvest` hook, and platform power-management paths can use the mode2 save/restore and halt hooks through the GFXHUB function table.

## Risks
Save/restore covers a large register set; missing fields can break low-power resume. Harvest programming must match shader-array fuse/VBIOS encoding or the driver can expose disabled units incorrectly. Halt relies on `GRBM_STATUS2` polling and VM range changes, so timing failures can affect reset or power transitions.

## Test/build signals
Build signals include successful GC 10.3 register references. Runtime validation includes GART enable logs, correct VM fault reporting, stable mode2 transitions, correct harvest masks on supported APUs, and no timeout in halt polling.
