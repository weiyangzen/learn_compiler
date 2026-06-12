# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v12_1.c

## Purpose
This file provides shared/newer GMC v12.1 helper functionality rather than a complete IP block descriptor. It supplies VM fault interrupt handling, TLB invalidation, PASID mapping, GC12 PTE/PDE flag encoding, GMC function registration, IRQ registration, and VRAM info setup.

## Important APIs/data structures
The exported functions are `gmc_v12_1_set_gmc_funcs`, `gmc_v12_1_set_irq_funcs`, and `gmc_v12_1_init_vram_info`. Internal tables are `gmc_v12_1_gmc_funcs`, `gmc_v12_1_irq_funcs`, and `gmc_v12_1_ecc_funcs`. Core state includes `adev->vmhub`, `adev->vmhubs_mask`, `adev->gfx`, `adev->mes`, `adev->irq.retry_cam_*`, `adev->vm_manager`, and `adev->gmc`.

## Control flow
VM fault IRQ enable/disable iterates over all active VM hubs and all 16 contexts, toggling each hub's `vm_cntx_cntl_vm_fault` bits while skipping GFXHUB during S0ix. Fault processing maps IH node ids to MMHUB or logical XCC, identifies retry faults, optionally delegates work away from the main IH ring, handles retry CAM doorbells, calls VM fault recovery, fast-paths KFD faults, and then logs task and L2 fault status. TLB flushing chooses MES PASID invalidation when available, otherwise scans VMID-to-PASID LUT entries and flushes selected hubs. PTE/PDE helpers convert local VRAM addresses, apply snooping and bus-atomic flags, and choose GFX12 memory types based on VM flags, BO placement, coherency, APU revision, and atomics support. VRAM info is set to HBM4 with a 384x64-bit width.

## Dependencies
The file depends on AMDGPU core, `gmc_v12_1.h`, `soc15_common.h`, SOC v1.0 IH client names, OSSSYS 7.1 register headers, and VMC IRQ source definitions.

## Integration points
GMC v12.0 code can call these exported setters to install v12.1 GMC and IRQ behavior. VM/ring code uses the installed `amdgpu_gmc_funcs` for flushes, PASID mappings, and PTE/PDE encoding. KFD participates through `kgd2kfd_vmfault_fast_path`.

## Risks
Retry fault recovery involves delegation, filtering, retry CAM doorbells, and node-to-XCC mapping; wrong ordering can lose or duplicate faults. MES PASID invalidation paths depend on scheduler version and hub masks. Coherency flag selection is sensitive to APU revision, local memory, atomics, and user-requested memory type.

## Test/build signals
Build signals include successful references to GFX12 PTE macros, SOC v1.0 client names, and OSSSYS 7.1 registers. Runtime signals include correct VM fault recovery/logging, valid retry CAM doorbell use, successful MES/direct TLB invalidation, and expected HBM4 VRAM metadata.
