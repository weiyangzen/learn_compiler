# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.c

## Purpose
This file implements MMHUB 4.2.0 support with multi-AID fanout. It programs VM/GART state across a mask of MMHUB instances, exposes XGMI information, handles XCP suspend/resume for selected instance masks, and exports the implementation through `mmhub_v4_2_0_funcs` plus `mmhub_v4_2_0_xcp_funcs`.

## Important APIs/Data Structures
The key exported structures are `mmhub_v4_2_0_funcs` and `struct amdgpu_xcp_ip_funcs mmhub_v4_2_0_xcp_funcs`. Most helpers have a `_mid_` form that accepts `mid_mask`; the public callbacks usually pass `adev->aid_mask`. `mmhub_client_ids_v4_2_0[][2]` drives fault-client decoding. `mmhub_v4_2_0_get_xgmi_info()` fills `adev->gmc.xgmi` node count, node ID, and segment size for A+A configurations.

## Control Flow
`mmhub_v4_2_0_init()` initializes each selected instance's VM hub offsets, distances, bank-select register, contexts-disable register, and VM callbacks, then initializes client names once. GART enable fans out over `adev->aid_mask`: choose `pdb0_bo` or GART page table, program VMID0 apertures, configure or disable system/AGP aperture depending on `pdb0_bo`, set default and protection-fault pages, configure TLB and cache, enable context 0 with VMID0 depth/block-size fields, disable identity aperture, configure VMIDs 1-15, and set invalidation ranges. XCP resume restores fault defaults and re-enables GART for a passed instance mask; suspend disables GART for that mask.

## Dependencies
The file depends on `amdgpu.h`, `mmhub_v4_2_0.h`, generated MMHUB 4.2.0 register headers, `soc15_common.h`, and `soc24_enum.h`. It relies on `for_each_inst`, `GET_INST`, `adev->aid_mask`, `adev->gmc.pdb0_bo`, XGMI/GMC fields, and XCP integration types.

## Integration Points
Generic MMHUB dispatch uses `mmhub_v4_2_0_funcs`. VM code uses each populated `adev->vmhub[AMDGPU_MMHUB0(i)]`. XCP partition suspend/resume can target only a subset of instances with `inst_mask`. XGMI topology setup calls `.get_xgmi_info`. Clock-gating integrates with ATC L2 and DAGB registers on instance 0 and is gated by `adev->cg_flags`.

## Risks
Multi-instance fanout increases the chance of partial initialization if `aid_mask` or `inst_mask` is wrong. `mmhub_v4_2_0_mid_setup_vmid_config()` assigns `hub->vm_cntx_cntl` after the outer loop using the last hub pointer and final `tmp`. Fault status is noted as 64-bit in a TODO, but printing only decodes LO32. SR-IOV early returns rely on PF setup. XGMI limits are hard-coded to four physical nodes with IDs 0-3.

## Test/Build Signals
Build should verify generated 4.2.0 LO32/HI32 register names, XCP types, and function table signatures. Runtime signals include successful initialization for every bit in `adev->aid_mask`, XCP suspend/resume over subset masks, correct XGMI node discovery in A+A mode, VM fault logs from LO32 status, and successful VM invalidations with PDE3 invalidation included.
