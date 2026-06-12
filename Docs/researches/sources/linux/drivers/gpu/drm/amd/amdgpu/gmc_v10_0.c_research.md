# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c

## Purpose
This file implements the GMC v10.0 IP block for GC 10/Navi-family devices. It coordinates memory-controller software initialization, VRAM/GART placement, GART allocation and enablement, VM fault interrupts, TLB invalidation, VM PTE/PDE encoding, hub-function selection, clock gating, and IP block lifecycle callbacks.

## Important APIs/data structures
The exported objects are `gmc_v10_0_ip_funcs` and `gmc_v10_0_ip_block`. Internal tables include `gmc_v10_0_gmc_funcs`, `gmc_v10_0_irq_funcs`, and `gmc_v10_0_ecc_funcs`. Key state lives in `adev->gmc`, `adev->vmhub`, `adev->gfxhub.funcs`, `adev->mmhub.funcs`, `adev->gart`, `adev->vm_manager`, `adev->umc`, and IRQ sources for VM faults and ECC.

## Control flow
Early init selects MMHUB, GFXHUB, GMC, IRQ, and UMC hooks, then sets private/shared apertures and noretry flags. Software init initializes hubs, VRAM metadata, VM hub masks, VM manager sizing, IRQ ids, DMA masks, BO management, GART allocation, VMID ranges, and RAS. Late init allocates invalidation engines, initializes RAS late state, and enables VM fault IRQs. Hardware init sets flush behavior, initializes golden registers, performs optional UTCL2 harvest, enables GART through GFXHUB/MMHUB, validates VRAM in emulation, and initializes UMC registers. Suspend/resume and hw fini route through GART disable/enable and IRQ put/get.

## Dependencies
The file depends on Linux firmware/PCI headers, DRM cache helpers, AMDGPU core, atom firmware, UMC v8.7, ATHUB/MMHUB/GFXHUB generation headers, SOC15/NBIO register helpers, and VMC IRQ source definitions.

## Integration points
This is the central GMC binding for v10 hardware. It selects `gfxhub_v2_0_funcs` or `gfxhub_v2_1_funcs`, selects MMHUB v2.0/v2.3, registers IRQ handlers, and exposes `amdgpu_gmc_funcs` used by VM code and rings for TLB flushes and PASID mappings.

## Risks
TLB invalidation has several paths: KIQ, MES-disabled direct RLC, semaphore-protected MMHUB, SR-IOV, and pre-KIQ setup. Incorrect hub selection or ACK handling can deadlock or timeout. VM fault handling must distinguish retry faults and update fault caches without flooding logs. VRAM/GART placement depends on XGMI offsets, BAR sizing, APU handling, and AGP policy. PTE flags must match GC 10 format and memory-type semantics.

## Test/build signals
Build coverage validates all selected generation headers and exported IP symbols. Runtime signals include the PCIE GART enabled log, successful VM fault IRQ registration, working TLB flush ACKs, correct VRAM/GART sizing, RAS initialization success, and clean suspend/resume.
