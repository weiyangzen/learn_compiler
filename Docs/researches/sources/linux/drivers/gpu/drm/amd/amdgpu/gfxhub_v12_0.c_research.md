# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c

## Purpose
This file implements single-GFXHUB VM/GART programming for GC 12.0.0-class hardware. It initializes the graphics VM hub register layout, enables/disables GART translation, configures VM contexts and L1/L2 caches, formats protection faults, and exports the GFXHUB callback table.

## Important APIs and Data Structures
- `gfxhub_v12_0_funcs` is the exported `amdgpu_gfxhub_funcs` table.
- `gfxhub_v12_0_vmhub_funcs` provides fault printing and invalidate request generation.
- `gfxhub_client_ids[]` maps v12 client IDs to names including WGS, DSM, and PA.
- `regGCVM_L2_CNTL3/4/5_DEFAULT` and `regGRBM_GFX_INDEX_DEFAULT` provide version-local defaults.
- The implementation fills `adev->vmhub[AMDGPU_GFXHUB(0)]` with register offsets, spacing, and fault masks.

## Control Flow
`init` records VM hub register offsets and callback pointers. `gart_enable` handles VF FB location programming when needed, then programs VMID0 page-table base/start/end, AGP/system apertures, scratch/default and dummy fault pages, TLB controls, L2 controls, VMID0 system context, identity aperture disablement, VMID contexts 1 through 15, and invalidate engine ranges. `gart_disable` clears all contexts and disables L1/L2 translation. Fault default setup disables CP halt on page fault and updates L2 fault default bits, including crash-on-fault when default redirection is disabled.

## Dependencies
The file depends on `amdgpu.h`, GC 12.0.0 offset/mask headers, SOC24 enum values, SOC15 register helpers, SR-IOV helpers, and AMDGPU GMC/VM-manager fields. It uses `adev->vm_manager.vram_base_offset` when calculating the system aperture default address, which differs from older MC-to-PA conversion paths.

## Integration Points
The function table is selected by higher-level GMC/GFXHUB setup for matching hardware. VM hub metadata supports generic VM invalidation and fault handling. Fault printer output integrates with common VM fault diagnostics.

## Risks
The file is similar to v11.5.0 but uses v12 register names and fault-status LO32 fields; copying changes between generations can silently select wrong masks or offsets. VF behavior is restricted to registers accessible from the guest. The VMID and invalidation engine loop bounds are hard-coded and should track hardware capabilities.

## Test and Build Signals
Build success confirms GC 12.0.0 register definitions and field masks. Runtime signals include successful GART bring-up, working GPUVM page-table base updates, valid invalidate requests, expected L2 cache setup, no spurious VM fault storms, and readable v12 client IDs in protection-fault logs.
