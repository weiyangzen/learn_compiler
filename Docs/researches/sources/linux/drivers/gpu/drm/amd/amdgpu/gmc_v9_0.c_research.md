# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c

## Purpose
This file implements the SOC15/GFX9 GMC block, covering memory placement, GART/VM hub setup, multi-hub TLB invalidation, page-table flag policy, VM fault and ECC interrupts, RAS integration, UMC/MMHUB/GFXHUB function selection, XGMI handling, HDP RAS binding, and memory partition support. It is the central memory-controller integration point for Vega, Raven/Renoir-family APUs, Arcturus/Aldebaran, and later GFX9.4.x devices.

## Important APIs/Data Structures
The exported items are `gmc_v9_0_ip_funcs`, `gmc_v9_0_ip_block`, and `gmc_v9_0_restore_registers`. The `amd_ip_funcs` table wires the lifecycle and clock/power hooks. The `amdgpu_gmc_funcs` table provides TLB/PASID flush, ring-emitted flush, PASID mapping, VM PDE/PTE formatting, per-page PTE override, VBIOS framebuffer sizing, and memory partition query/request/reset decisions. IRQ tables cover VM faults and UMC ECC interrupts. Static client-ID tables decode GFXHUB/MMHUB faults, while UMC/MMHUB/GFXHUB/RAS setup helpers populate subsystem function pointers on `adev`.

## Control Flow
Early init detects XGMI support, APP APU mode, and installs GMC, IRQ, UMC, MMHUB, MMHUB RAS, GFXHUB, HDP RAS, MCA RAS, and XGMI RAS functions. Software init initializes GFXHUB/MMHUB register maps, sets invalidate locking, derives VRAM type/width/vendor, configures VM hub masks by GC/MMHUB topology, adjusts VM size for 48-bit address spaces, registers VMC/UTCL2/DF IRQ IDs, sets DMA mask width, initializes MC placement, memory ranges for multi-AID GPUs, BO/GART state, NPS details, VM manager, saved registers, RAS software, and sysfs for multi-AID systems.

Hardware init programs golden registers, disables VGA aperture access when display state exists, enables MMHUB power gating, initializes HDP registers and flushes HDP, applies fault-default policy to GFXHUB/MMHUB, flushes VMID0 on every active hub, initializes UMC registers, and enables GART through GFXHUB/MMHUB callbacks. Suspend/fini disables GART, unwinds MMHUB power gating, and releases VM fault/ECC IRQs unless minimal init skipped them. Resume refreshes memory ranges after NPS reset requests before re-running hardware init.

TLB invalidation builds `VM_INVALIDATE_ENG0_REQ` payloads with all L1/L2 invalidation bits, chooses KIQ/register-wait or direct MMIO paths, optionally uses VM invalidate semaphores, and handles multiple VM hubs. PASID flush scans ATC VMID/PASID mappings and can flush all hubs. VM fault interrupt processing maps IH client/node data to MMHUB/GFXHUB instances, handles retry faults via GMC/KFD fast paths, logs task and client information, reads/clears L2 fault status, and updates the VM fault cache.

## Dependencies
The file depends on AMDGPU core memory, VM, BO, IRQ, RAS, XGMI, KFD, GFX, NBIO, DF, SMUIO, HDP, MMHUB, GFXHUB, ATHUB, and UMC infrastructure. Register dependencies include SOC15 DCE, GC, MMHUB, ATHUB, HDP-facing offsets, UMC ECC address tables, and generated field masks. It delegates major hardware work to `adev->gfxhub.funcs`, `adev->mmhub.funcs`, `adev->umc.funcs`, RAS block helpers, and common GMC memory-partition helpers.

## Integration Points
The exported IP block is selected for GFX9-era devices and becomes the hub for VM management across GFXHUB/MMHUB instances. Common VM code uses its PDE/PTE and TLB callbacks; command rings use emitted invalidation and PASID mapping helpers; IRQ dispatch uses VM fault and ECC source tables; KFD is integrated through retry-fault fast paths and PASID task reporting; RAS uses UMC/MMHUB/HDP/MCA/XGMI function assignments; HDP init is called during GMC hardware init; memory partition sysfs and NPS reset flow integrate with multi-AID platforms.

## Risks
The largest risk is topology branching: behavior differs by GC, MMHUB, UMC, XGMI, SR-IOV, APU, APP APU, multi-AID, and S0ix state. A wrong VM hub mask or instance mapping can flush the wrong hub or miss faults. TLB invalidation has several synchronization paths with semaphores, KIQ, direct MMIO, and timeout handling, making races around power gating and GFXOFF sensitive. PTE coherence and MTYPE selection depends on VRAM locality, XGMI hive membership, NUMA nodes, coherent BO flags, and module parameters. RAS/ECC IRQ enablement must avoid unsupported SR-IOV, host-XGMI, and APP APU configurations. Memory partition reset flags must stay consistent with NBIO/PSP-supported mode changes.

## Test/Build Signals
Build should resolve all hub, UMC, RAS, XGMI, and SOC15 symbols. Runtime signals include VM hub masks matching the device topology, successful GART enable logs with PTB and optional PDB0 addresses, no VM flush ACK timeout messages, VM fault logs naming the correct hub/client, ECC IRQ registration only when supported, and successful suspend/resume including `gmc_v9_0_restore_registers`. Multi-AID tests should validate memory range/sysfs setup and NPS reset reinitialization.
