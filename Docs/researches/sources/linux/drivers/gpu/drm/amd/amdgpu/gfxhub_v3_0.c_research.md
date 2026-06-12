# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c

## Purpose
This file implements GFXHUB v3.0 graphics VM hub programming for GC 11.0.0-style hardware. It configures graphics-side page translation, invalidation, L2 fault behavior, and VM hub metadata used by GMC v11.

## Important APIs/data structures
The exported table is `gfxhub_v3_0_funcs`. It provides framebuffer location, MC framebuffer offset, page-table base programming, GART enable/disable, fault-default control, and init callbacks. `gfxhub_v3_0_vmhub_funcs` supplies fault-status decoding and invalidation request creation. The main state is `adev->vmhub[AMDGPU_GFXHUB(0)]`, `adev->gmc`, `adev->vm_manager`, and `adev->gart`.

## Control flow
`init` records GCVM register offsets, context and invalidation distances, fault masks, and vmhub helper hooks. GART enable optionally writes framebuffer base/top, initializes GART and system apertures, enables TLB and L2 cache, enables system domain context0, disables identity aperture, programs VMID1-15, and sets invalidation address ranges. Disable clears all contexts and shuts down L1/L2 pieces. Fault-default control first adjusts `CP_DEBUG` for the fault-related CP behavior, then toggles each L2 protection default bit and crash-on-fault bits.

## Dependencies
The file depends on `amdgpu.h`, `gfxhub_v3_0.h`, GC 11.0.0 offset/mask/default headers, `navi10_enum.h`, and `soc15_common.h`. It uses preregistered SOC15 field macros and the global `amdgpu_noretry` setting for VMID retry behavior.

## Integration points
`gmc_v11_0.c` selects this table for most GC 11 variants. GMC TLB flush code uses the `amdgpu_vmhub` data and `get_invalidate_req` hook populated here.

## Risks
The code is tightly bound to GC 11.0.0 register names and default values. Using `amdgpu_noretry` instead of per-device `adev->gmc.noretry` means global module policy directly affects VMID retry programming. Incorrect CP debug or protection-fault defaults can change whether faults are redirected, reported, or crash the GPU.

## Test/build signals
Compilation verifies GC 11.0.0 register definitions. Runtime signals include successful GART enable on GMC v11 devices, correct L2 fault printouts, working VM invalidations, and no graphics VM fault storm under mapped workloads.
