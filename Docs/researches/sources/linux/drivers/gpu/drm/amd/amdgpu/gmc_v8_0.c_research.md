# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.c

## Purpose
This file implements the VI/Polaris GMC v8 memory controller block. It extends the v7 pattern for Tonga, Fiji, Carrizo, Stoney, Polaris, and related devices with generation-specific golden registers, MC firmware loaders, GART/VM setup, VM fault interrupts, reset stages, and clock-gating reporting.

## Important APIs/Data Structures
The exported descriptors are `gmc_v8_0_ip_block`, `gmc_v8_1_ip_block`, and `gmc_v8_5_ip_block`, all using `gmc_v8_0_ip_funcs`. The IP function table includes the normal lifecycle plus `check_soft_reset`, `pre_soft_reset`, `soft_reset`, and `post_soft_reset`. `gmc_v8_0_gmc_funcs` exposes TLB flushes, PASID flushes, ring-emitted flushes, PASID mapping, PRT control, PDE/PTE flag handling, and VBIOS framebuffer sizing. `gmc_v8_0_irq_funcs` provides VM fault interrupt state and processing. Static golden-setting arrays and MC clock-gating routines encode ASIC-specific register programming.

## Control Flow
Early init installs the GMC and IRQ callbacks and configures fixed shared/private VM apertures. Software init sets the VM hub mask, determines VRAM type, registers legacy VM fault IRQs, configures 40-bit VM and DMA limits, requests MC firmware, initializes VRAM/GART placement, starts BO/GART allocation, initializes the VM manager, and allocates KFD VM fault storage. Hardware init programs golden registers, programs MC/HDP apertures, loads Tonga or Polaris-style MC firmware for non-APU ASICs, enables GART, and optionally performs emulation VRAM checking.

The GART path programs L1/L2 VM controls, VMID0 physical GART context, VMID1-15 GPUVM contexts, fault-default behavior, and an initial TLB flush. TLB invalidation remains register based for direct flushes, with ring paths emitting page-table-base updates and invalidation requests. VM fault handling mirrors v7: optional software IH delegation, fault register read/clear, fault cache update, ratelimited decode logging, and KFD fault-info capture. Reset is split into check/pre/soft/post stages so the driver can stop MC, assert SRBM reset bits, and resume MC around block reset.

## Dependencies
The implementation depends on AMDGPU core device, VM, GART, BO, IRQ, KFD, GEM, firmware, and AtomBIOS helpers. It includes VI-era GMC, BIF, OSS, DCE, and IV source register definitions and uses low-level MMIO helpers throughout. Firmware dependencies are declared for Tonga and Polaris MC binaries, including `_k` and `polaris12_32` variants chosen by ASIC and revision logic.

## Integration Points
ASIC selection code installs one of the v8 block descriptors. Common AMDGPU memory management calls the GMC function table for page-table formatting and TLB invalidations; command rings call the emit helpers; KFD consumes PASID mapping and VM fault info; the IRQ framework routes legacy page-invalid and memory-protection faults to this block. HDP programming is partly embedded in `gmc_v8_0_mc_program`, while clock-gating state is exposed through the IP block power-management hooks.

## Risks
The file contains multiple ASIC-specific paths, especially MC firmware loading and golden-register programming, so chip/revision selection mistakes can be fatal at init. GART flags differ from v7 by enabling executable PTEs by default, which affects VM permission behavior. VM fault handling changes interact with `amdgpu_vm_fault_stop` and PRT mode. Reset sequencing relies on cached `adev->gmc.srbm_soft_reset`; losing that state can skip required MC stop/resume. SR-IOV paths deliberately avoid some clock-gating work and must not be collapsed into bare-metal behavior.

## Test/Build Signals
Build signals include successful compilation with GMC 8.1 register headers and firmware names. Runtime signals include correct MC firmware log output, PCIE GART enabled with a valid table address, no MC idle timeout warnings, successful VM fault IRQ registration, and clean suspend/resume/reset paths. Clock-gating tests should show MC MGCG/LS flags only where supported, especially Fiji-specific handling.
