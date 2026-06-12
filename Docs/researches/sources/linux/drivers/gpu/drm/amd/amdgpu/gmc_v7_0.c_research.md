# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.c

## Purpose
This file implements the CIK/GMC v7 memory controller block for AMDGPU. It owns memory controller setup, MC firmware loading, VRAM/GART placement, GPUVM/GART enablement, VM fault interrupts, basic reset handling, and generation-specific MC/BIF/HDP clock-gating for v7.0 and v7.4 block descriptors.

## Important APIs/Data Structures
The primary exported descriptors are `gmc_v7_0_ip_block` and `gmc_v7_4_ip_block`, both using `gmc_v7_0_ip_funcs`. The `amd_ip_funcs` table wires the block lifecycle: `early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, suspend/resume, idle/wait, soft reset, and clock/power gating. The `amdgpu_gmc_funcs` table provides VM services such as `flush_gpu_tlb`, PASID flush, ring-emitted TLB flush, PASID mapping, PRT control, VM PDE/PTE flag shaping, and VBIOS framebuffer sizing. The `amdgpu_irq_src_funcs` table handles VM fault interrupt enablement and processing.

## Control Flow
Initialization starts in `gmc_v7_0_early_init`, which installs GMC and IRQ function tables and configures shared/private aperture ranges. `gmc_v7_0_sw_init` marks GFXHUB 0 active, derives VRAM type, registers legacy VM fault IRQ IDs, adjusts VM size to a 40-bit address model, sets DMA constraints, requests MC firmware when required, initializes MC sizing and placement, initializes BO/GART state, and starts the VM manager. Hardware init then programs golden registers, programs MC apertures and HDP state, loads MC firmware for non-APU devices, enables GART/VM contexts, and optionally checks VRAM in emulation mode.

GART enablement programs L1/L2 VM controls, VMID0 page table range/base/default fault address, empty VMID1-15 page table bases, context fault policy, and Kaveri CHUB VM bypass. TLB flushes are direct register writes to `VM_INVALIDATE_REQUEST`; ring-emitted flushes also update the VM context page table base. VM fault processing can delegate to a software IH ring, reads fault address/status/client registers, clears the status latch, updates the VM fault cache, logs decoded faults, and records KFD fault details for KFD-owned VMIDs.

## Dependencies
The file depends on AMDGPU core memory management, VM, IRQ, GEM, KFD, firmware, and AtomBIOS helpers. Hardware access uses CIK, BIF, GMC, OSS, DCE, and IV source register headers plus `RREG32`/`WREG32` and field macros. Firmware loading depends on `amdgpu_ucode_request` and the `mc_firmware_header_v1_0` layout for Bonaire, Hawaii, and Topaz MC images.

## Integration Points
The descriptors are consumed by ASIC setup for CIK devices. The GMC callbacks are called by common VM/GART code, command rings, KFD PASID/VMID handling, suspend/resume paths, and the AMDGPU IRQ dispatcher. The MC placement code calls common `amdgpu_gmc_*_location` helpers, BO initialization enters TTM/GEM memory management, and VM fault reporting feeds both the generic fault cache and KFD's `kfd_vm_fault_info`.

## Risks
Incorrect register sequencing can leave the memory controller blacked out, expose wrong VRAM/GART apertures, or wedge VM fault handling. MC firmware loading is conditional by ASIC type; a wrong chip name or missing firmware blocks hardware init on dGPUs. VM fault policy is controlled by `amdgpu_vm_fault_stop`, so changes can silently alter whether faults are redirected to the dummy page or surfaced. The soft-reset path blackouts and resumes MC around SRBM reset bits, which is sensitive to APU versus dGPU differences. Clock-gating writes touch MC, BIF, and HDP registers and must respect `adev->cg_flags`.

## Test/Build Signals
Build should compile with CIK register headers and resolve firmware declarations. Runtime signals include successful MC firmware request/load, logs showing PCIE GART enabled with a valid table address, no `Wait for MC idle timedout` warnings, VM fault IRQ registration, and successful suspend/resume with VMID reset. Fault-injection or invalid VM mappings should produce decoded VM fault logs without losing the interrupt stream.
