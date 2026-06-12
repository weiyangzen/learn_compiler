# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c

## Purpose
This file implements GMC v11.0 for GC 11-generation devices. It provides the memory-controller IP lifecycle, VM fault handling, TLB invalidation, page-table encoding, VRAM/GART placement, hub selection, RAS/UMC integration, and clock/power hooks for this hardware generation.

## Important APIs/data structures
The exported symbols are `gmc_v11_0_ip_funcs` and `gmc_v11_0_ip_block`. The main internal interfaces are `gmc_v11_0_gmc_funcs`, `gmc_v11_0_irq_funcs`, and `gmc_v11_0_ecc_funcs`. It selects among `gfxhub_v3_0_funcs`, `gfxhub_v3_0_3_funcs`, `gfxhub_v11_5_0` support, and several MMHUB v3 variants based on IP versions. It updates `adev->gmc`, `adev->vmhub`, `adev->vm_manager`, `adev->gfxhub`, `adev->mmhub`, `adev->umc`, and IRQ sources.

## Control flow
Early init installs the generation-specific function tables and aperture defaults. Software init initializes GFXHUB/MMHUB metadata, locks, VRAM characteristics, VM hub masks, VM size, interrupt IDs, DMA mask, BO/GART state, VMID layout, and RAS. Late init allocates invalidation engines and enables VM fault IRQs. Hardware init programs golden registers, enables GART through GFXHUB/MMHUB, sets fault defaults, and initializes UMC registers. TLB flushing writes invalidation requests via KIQ/MES or direct register paths and can flush by PASID after scanning VMID-to-PASID mappings. Fault processing handles retry faults, records L2 status, updates the fault cache, prints task information, and decodes the L2 fault through the selected VM hub.

## Dependencies
The file depends on Linux firmware/PCI headers, DRM cache helpers, AMDGPU core, atom firmware, UMC v8.10, ATHUB/MMHUB/GFXHUB v3 headers, SOC15/NBIO helpers, and VMC IRQ source definitions.

## Integration points
This file is the generation coordinator between AMDGPU core VM code and GC 11/MMHUB hardware. It exposes `amdgpu_gmc_funcs` to VM/ring code and registers the IP block callbacks consumed by AMDGPU device bring-up and power management.

## Risks
Version selection is broad and sensitive; selecting the wrong GFXHUB/MMHUB table can program invalid registers. Retry-fault handling, KIQ/MES invalidation, and direct ACK polling all depend on power state and firmware readiness. PTE/PDE encoding must match GC 11 semantics, especially memory type, PRT, snooping, and translate-further behavior. Suspend/resume must restore VMID state without losing GART programming.

## Test/build signals
Build signals include successful references to GC 11, MMHUB v3, and UMC v8.10 symbols. Runtime signals include GART enable logs, successful VM fault and ECC IRQ registration, acknowledged TLB flushes, correct VM fault decode, and clean suspend/resume on v11 devices.
