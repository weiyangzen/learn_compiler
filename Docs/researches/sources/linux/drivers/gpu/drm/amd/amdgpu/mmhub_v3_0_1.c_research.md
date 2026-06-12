# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.c

## Purpose
This file implements the MMHUB 3.0.1 backend for the AMDGPU memory-management hub. It wires MMHUB register offsets into `adev->vmhub[AMDGPU_MMHUB0(0)]`, programs VMID0/GART apertures, configures L1 TLB and L2 cache behavior, sets VM fault defaults, records client-id names for fault diagnostics, and exports the implementation through `mmhub_v3_0_1_funcs`.

## Important APIs/Data Structures
The exported API is `const struct amdgpu_mmhub_funcs mmhub_v3_0_1_funcs`, with callbacks for `init`, `get_fb_location`, `get_mc_fb_offset`, `gart_enable`, `gart_disable`, `set_fault_enable_default`, `set_clockgating`, `get_clockgating`, and `setup_vm_pt_regs`. `mmhub_v3_0_1_vmhub_funcs` supplies `print_l2_protection_fault_status` and `get_invalidate_req` to the generic VM hub layer. The static `mmhub_client_ids_v3_0_1[][2]` table maps read/write client IDs to human-readable names used by `amdgpu_mmhub_client_name`.

## Control Flow
`mmhub_v3_0_1_init()` fills the VM hub register addresses, stride distances, fault interrupt mask, VM hub callbacks, and MMHUB client table. `mmhub_v3_0_1_gart_enable()` then sequences GART setup: program VMID0 page table base/start/end, program AGP/system/default/protection-fault apertures, enable L1 TLB, enable and invalidate L2 cache, enable system domain context 0, disable identity aperture, configure VMIDs 1-15, and initialize 18 invalidation engines to full-range invalidation. `mmhub_v3_0_1_gart_disable()` clears all 16 contexts, disables the L1 TLB advanced model, disables L2 cache, and clears L2 control 3.

## Dependencies
The implementation depends on `amdgpu.h`, `mmhub_v3_0_1.h`, generated MMHUB 3.0.1 register offset/mask headers, `navi10_enum.h`, and `soc15_common.h`. It relies heavily on AMDGPU register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `SOC15_REG_OFFSET`, and bitfield helpers `REG_SET_FIELD`/`REG_GET_FIELD`.

## Integration Points
The generic GMC/VM code calls through `adev->mmhub.funcs` once this function table is selected for the ASIC. The VM invalidation path uses the populated `struct amdgpu_vmhub` offsets and `mmhub_v3_0_1_get_invalidate_req()`. Fault reporting integrates with `adev->mmhub` client-info lookup. Clock-gating state integrates with `AMD_CG_SUPPORT_MC_MGCG` and `AMD_CG_SUPPORT_MC_LS` flags via `regMM_ATC_L2_MISC_CG`.

## Risks
Register programming is order-sensitive: incorrect GART, TLB, L2, or VMID setup can cause GPU page faults or hangs. VMID configuration assumes VMIDs 1-15 map to `regMMVM_CONTEXT1_*` offsets and stores only the final context value in `hub->vm_cntx_cntl`. `mmhub_v3_0_1_get_clockgating()` sets `*flags = 0` for SR-IOV VFs but does not return immediately, so a VF could still read the clock-gating register if reached. Fault behavior is affected by global `amdgpu_noretry`.

## Test/Build Signals
Build coverage should compile this file with the generated `mmhub_3_0_1_*` headers and validate that `struct amdgpu_mmhub_funcs` callback signatures still match. Runtime signals include successful GART enable/disable during GPU init, VM fault logs that decode client IDs, valid framebuffer base/offset reads, VM invalidation completion, and clock-gating flag reporting.
