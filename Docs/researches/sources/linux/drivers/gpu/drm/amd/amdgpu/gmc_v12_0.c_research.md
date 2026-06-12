# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v12_0.c

## Purpose
This file implements the GMC v12.0 IP block for newer SOC24/GC 12 devices. It coordinates VM hub selection, memory initialization, VM fault and ECC interrupts, TLB invalidation, PTE/PDE formatting, DCC alignment, VRAM/GART placement, and the standard AMDGPU IP lifecycle.

## Important APIs/data structures
The exported symbols are `gmc_v12_0_ip_funcs` and `gmc_v12_0_ip_block`. Internal tables include `gmc_v12_0_gmc_funcs`, `gmc_v12_0_irq_funcs`, and `gmc_v12_0_ecc_funcs`. The file also integrates with `gmc_v12_1` helpers where appropriate, GFXHUB v12.0/v12.1 function tables, MMHUB v4.1/v4.2 tables, ATHUB v4.1, UMC v8.14, and `adev->gmc`, `adev->vmhub`, `adev->vm_manager`, and `adev->mes`.

## Control flow
Early init installs GMC/MMHUB/GFXHUB/UMC/IRQ hooks and aperture policy. Software init initializes hub metadata, VRAM info, MALL or memory attributes, VM hub masks, VM sizing, IRQ ids, DMA masks, BO and GART objects, VMID layout, and RAS. GART enable initializes GFXHUB and MMHUB, HDP registers, flushes HDP, applies fault-default policy, and enables interrupts. TLB flushing can target a single VM hub or PASID and uses KIQ/MES or direct register polling depending on firmware readiness, hub type, and power state. Fault handling parses 57-bit-style source data, handles retry faults, delegates recoverable faults when needed, updates fault caches, and prints decoded hub status. PTE/PDE helpers apply GC12 flag formats and memory-type decisions.

## Dependencies
The file depends on Linux firmware/PCI headers, DRM cache helpers, AMDGPU core and atom firmware, SOC24/SOC15 helpers, OSSSYS/VMC IRQ headers, NBIF v6.3.1, GFXHUB v12 headers, MMHUB v4 headers, ATHUB v4.1, and UMC v8.14.

## Integration points
This is the primary GMC v12 coordinator used by AMDGPU device bring-up. It selects hub implementations, exposes `amdgpu_gmc_funcs` to VM and ring code, and registers VM fault/ECC interrupt behavior. It also calls into v12.1 helper functions for shared or newer behavior where the included headers expose them.

## Risks
Newer VM fault handling includes retry CAM, MES invalidation, multiple hubs, and power-aware GFXHUB skips, making ordering and readiness checks critical. PTE memory-type handling and DCC alignment are hardware-sensitive. Mismatched GFXHUB/MMHUB selection can break all address translation. Incorrect fault-default settings can hide faults or create fault storms.

## Test/build signals
Build signals include successful SOC24, GC12, MMHUB v4, and UMC v8.14 references. Runtime signals include GART enable logs, correct DCC alignment, working MES/KIQ TLB invalidations, VM fault IRQ behavior, and successful suspend/resume on v12 devices.
