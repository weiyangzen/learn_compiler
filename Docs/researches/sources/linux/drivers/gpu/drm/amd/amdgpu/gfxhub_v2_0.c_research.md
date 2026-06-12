# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c

## Purpose
This file implements GFXHUB v2.0 VM hub programming for Navi 1x-style GC 10.1 hardware. It supplies the register-level operations used by GMC to enable graphics-side virtual memory translation and diagnose graphics VM faults.

## Important APIs/data structures
The exported object is `gfxhub_v2_0_funcs`. Internally, `gfxhub_v2_0_vmhub_funcs` provides `print_l2_protection_fault_status` and `get_invalidate_req`. The file populates `struct amdgpu_vmhub` fields such as context page-table registers, invalidation engine registers, L2 fault registers, distance values, fault masks, and `vmhub_funcs`.

## Control flow
`gfxhub_v2_0_init` records register offsets and masks in `adev->vmhub[AMDGPU_GFXHUB(0)]`. GART enable programs VMID0 page-table base and range, system and protection-fault apertures, L1 TLB, L2 cache controls, system domain context0, identity-aperture disable registers, VMID1-15 contexts, and invalidation address ranges. GART disable clears all contexts, disables the L1 TLB and advanced driver model, and disables L2 cache outside SR-IOV. Fault-default updates set redirect-to-default behavior or crash-on-fault bits. Fault printing decodes client id, walker, permission, mapping, and read/write fields.

## Dependencies
The file depends on `amdgpu.h`, `gfxhub_v2_0.h`, GC 10.1.0 offset/mask/default headers, `navi10_enum.h`, and `soc15_common.h`. It relies on SOC15 register helpers and AMDGPU memory fields such as GART range, AGP range, scratch page, dummy page, `vm_manager`, and SR-IOV state.

## Integration points
`gmc_v10_0.c` selects `gfxhub_v2_0_funcs` for GC versions not handled by v2.1. The table connects GMC lifecycle operations to GFXHUB register programming and supplies VM invalidation request formatting for GMC TLB flush paths.

## Risks
Register defaults and field names are generation-specific; using this table on mismatched GC hardware would corrupt VM setup. SR-IOV skips selected L2 programming because PF owns it. `translate_further`, `gmc.noretry`, and VM manager sizing directly affect page-walk behavior and retry faults.

## Test/build signals
Compilation validates GC 10.1.0 register definitions. Runtime signals include successful PCIE GART enable, correct VM fault decoding, working TLB invalidation acknowledgements, and absence of graphics VM faults during memory mappings.
