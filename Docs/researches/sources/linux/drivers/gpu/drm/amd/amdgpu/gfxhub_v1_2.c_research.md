# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c

## Purpose
This file implements GFXHUB v1.2 graphics VM hub setup for GC 9.4.3-style multi-XCC devices. It programs GART apertures, system apertures, VMID contexts, TLB/cache controls, fault defaults, invalidation ranges, XGMI information, and XCP suspend/resume hooks.

## Important APIs/data structures
The exported objects are `gfxhub_v1_2_funcs` and `gfxhub_v1_2_xcp_funcs`. The function table provides `get_mc_fb_offset`, `setup_vm_pt_regs`, `gart_enable`, `gart_disable`, `set_fault_enable_default`, `init`, and `get_xgmi_info`. The implementation operates on `struct amdgpu_device`, `struct amdgpu_vmhub`, `adev->gfx.xcc_mask`, `adev->gmc`, `adev->vm_manager`, `adev->gart`, and XCP instance masks.

## Control flow
Initialization computes an XCC mask from `adev->gfx.xcc_mask` and fills each corresponding `adev->vmhub[AMDGPU_GFXHUB(i)]` with register offsets and distances. GART enable iterates over selected XCCs, installs VMID0 page-table base registers, configures the GART range, programs AGP/system/default/fault apertures, enables L1 TLB and L2 cache controls, enables context0, disables identity apertures, sets VMID1-15 contexts, and programs invalidation ranges. Disable reverses the context and cache/TLB state. Fault-default updates write the L2 protection fault control register for all selected XCCs. XCP resume chooses fault behavior from `amdgpu_vm_fault_stop` and re-enables selected XCCs; suspend disables them.

## Dependencies
The file depends on `amdgpu.h`, `amdgpu_xcp.h`, `gfxhub_v1_2.h`, `gfxhub_v1_1.h`, GC 9.4.3 register offset/mask headers, `vega10_enum.h`, and `soc15_common.h`. It uses SOC15 register access macros, `for_each_inst`, `GET_INST`, `NUM_XCC`, `GENMASK`, and SR-IOV helpers.

## Integration points
GMC generation code assigns `adev->gfxhub.funcs` to `gfxhub_v1_2_funcs`. XCP partitioning code uses `gfxhub_v1_2_xcp_funcs` to suspend or resume only a subset of XCCs. XGMI data feeds GMC address placement and per-node VRAM offsets.

## Risks
The multi-XCC loops rely on the instance mask matching actual hardware layout. SR-IOV paths intentionally skip cache and identity-aperture programming, so PF/VF responsibilities must stay aligned. `pdb0_bo`, `translate_further`, `connected_to_cpu`, and APP APU conditions alter aperture and cache behavior; incorrect state can produce VM faults or invalid address translation. XGMI validation rejects topology values above 8 nodes.

## Test/build signals
Build signals include successful resolution of GC 9.4.3 register fields and XCP structures. Runtime signals include clean GART enable/disable, correct per-XCC VM hub offsets, successful XCP suspend/resume, absence of VM fault storms, and valid XGMI node data.
