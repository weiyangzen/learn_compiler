# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c

## Purpose
This file implements MMHUB 3.0.2 register setup and dispatch hooks. It is structurally close to 3.0.1 but adds SR-IOV guardrails around PF-owned registers, uses a different client-id table, and records `vm_l2_bank_select_reserved_cid2`.

## Important APIs/Data Structures
`mmhub_v3_0_2_funcs` is the exported `amdgpu_mmhub_funcs` table. `mmhub_v3_0_2_vmhub_funcs` provides VM fault printing and invalidation request construction. `mmhub_client_ids_v3_0_2[][2]` maps MMHUB clients such as DCEDMC, MPIO, HDP, LSDMA, JPEG, VCN/VCNU, and debug clients.

## Control Flow
Initialization fills the VM hub register offsets, distances, fault interrupt mask, bank-select reserved CID2 register, and client table. GART enable writes VMID0 page table base/range, AGP/system/default/protection-fault aperture state, TLB control, L2 cache settings, context 0, identity aperture disable, VMID 1-15 context setup, and invalidation ranges. Several steps return early under `amdgpu_sriov_vf(adev)` because the physical function programs inaccessible L2/cache/identity/fault registers. Clock-gating callbacks exist but their body is marked `TODO`, so set/get are effectively no-ops except for the SR-IOV guard.

## Dependencies
The file depends on `amdgpu.h`, `mmhub_v3_0_2.h`, MMHUB 3.0.2 generated register headers, `navi10_enum.h`, and `soc15_common.h`. It uses AMDGPU GMC state (`adev->gmc`, `adev->gart`, `adev->vm_manager`, `adev->dummy_page_addr`) and SOC15 register helpers.

## Integration Points
The exported function table integrates with AMDGPU GMC/MMHUB selection. `mmhub_v3_0_2_get_invalidate_req()` is used by generic VM invalidation. Fault decoding integrates with `amdgpu_mmhub_init_client_info()` and `amdgpu_mmhub_client_name()`. SR-IOV behavior integrates with host/PF programming assumptions.

## Risks
The clock-gating functions are incomplete and can under-report or fail to change clock-gating state. SR-IOV early returns are necessary but can hide missing PF setup if host-side programming is wrong. `hub->vm_cntx_cntl` captures only the final VMID template. Register offset/distance assumptions must match generated register layout.

## Test/Build Signals
Compile signals include compatibility with MMHUB 3.0.2 generated masks and `amdgpu_mmhub_funcs`. Runtime signals include successful init on 3.0.2 ASICs in bare-metal and SR-IOV VF modes, valid decoded VM fault clients, no L2/cache register access faults in VF mode, and correct VM invalidation behavior.
