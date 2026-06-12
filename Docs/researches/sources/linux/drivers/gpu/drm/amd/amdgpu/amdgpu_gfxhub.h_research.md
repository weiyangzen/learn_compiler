# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gfxhub.h

## Purpose
`amdgpu_gfxhub.h` defines the interface for graphics VM hub operations. It is a small contract header that lets ASIC-specific gfxhub implementations publish common operations for frame-buffer discovery, GART setup, VM page-table register programming, fault enablement, XGMI information, UTCL2 harvesting, mode2 save/restore, and hub halt.

## Important APIs/Data Structures
- `struct amdgpu_gfxhub_funcs` contains callbacks: `get_fb_location`, `get_mc_fb_offset`, `setup_vm_pt_regs`, `gart_enable`, `gart_disable`, `set_fault_enable_default`, `init`, `get_xgmi_info`, `utcl2_harvest`, `mode2_save_regs`, `mode2_restore_regs`, and `halt`.
- `struct amdgpu_gfxhub` stores the active callback table.

## Control Flow
This header has no executable logic. Driver initialization code assigns an ASIC-specific `amdgpu_gfxhub_funcs` table to `adev` state. GMC and VM setup paths then call through these functions to program graphics VM hub registers and enable or disable GART translation.

## Dependencies
The file assumes `struct amdgpu_device` is visible to includers. It uses standard kernel integer types for VMID and page-table base arguments. The callbacks conceptually depend on GMC/GART, VMHUB register programming, XGMI, and mode2 reset flows.

## Integration Points
The gfxhub interface bridges common memory-management code and generation-specific graphics hub register files. It integrates with GART enable/disable, VMID0/page-table setup, XGMI topology discovery, fault handling defaults, and mode2 save/restore paths.

## Risks
The structure is pure function-pointer dispatch, so missing callbacks or wrong assignments cause runtime failures in users rather than compile-time checks. Register semantics differ by ASIC generation; callbacks must match the hub version used by the device. Mode2 save/restore and halt operations are reset-sensitive and can corrupt VM state if called in the wrong order.

## Test/Build Signals
Build coverage comes from ASIC files initializing every callback they use. Runtime signals include successful GART enable, working VM fault reporting, correct XGMI information, and stable resume/reset behavior through mode2 save/restore.
