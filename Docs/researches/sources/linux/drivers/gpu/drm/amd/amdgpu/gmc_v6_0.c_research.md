# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.c

## Purpose
This file implements the older GMC v6.0 IP block for Southern Islands-era AMDGPU hardware. It handles memory-controller firmware loading, VRAM/GART setup, VM page-table encoding, VM fault interrupts, clock/power gating controls, soft reset, and the AMDGPU IP block lifecycle.

## Important APIs/data structures
The exported object is `gmc_v6_0_ip_block`; internal tables include `gmc_v6_0_ip_funcs`, `gmc_v6_0_gmc_funcs`, and `gmc_v6_0_irq_funcs`. Important state includes `adev->gmc`, `adev->gart`, `adev->mc.fw`, `adev->vm_manager`, `adev->irq`, and memory-controller registers from BIF, OSS, GMC, and DCE headers. The file declares firmware blobs for Tahiti, Pitcairn, Verde, Oland, Hainan, and SI58.

## Control flow
Early init installs GMC and IRQ callbacks. Software init loads microcode, initializes VRAM/MC layout, sets VM manager sizing, registers VM fault IRQs, initializes BO management, and allocates the GART table. Hardware init stops the MC, loads MC firmware, programs VRAM/GART locations and page-table registers, resumes the MC, enables GART, and waits for idle. GART enable programs VM context0, page table base/range, fault defaults, L2/system aperture behavior, and PRT when requested. Fault processing decodes the fault address/status and logs the client. Suspend/resume and hw fini disable/re-enable GART and MC programming. Clock-gating helpers toggle MC, BIF, and HDP gating registers; soft reset targets MC/HDP-related blocks when status bits indicate activity.

## Dependencies
The file depends on Linux firmware/module/PCI headers, DRM cache helpers, AMDGPU core, ucode and GEM helpers, SI-era BIF/OSS/GMC/DCE register headers, and `si_enums.h`.

## Integration points
AMDGPU IP block registration uses `gmc_v6_0_ip_block`. Core VM code uses `gmc_v6_0_gmc_funcs` for TLB flushes and PTE/PDE formatting. IRQ core uses the VM fault source functions. Firmware loading integrates with the kernel firmware subsystem through `MODULE_FIRMWARE` declarations.

## Risks
Firmware selection and loading are mandatory for MC bring-up on these devices; wrong firmware or failed loading blocks hardware init. Register programming is older and less abstracted than SOC15 paths, so suspend/resume, soft reset, and clock gating are sensitive to bit definitions. VRAM type conversion and GART setup must match SI memory-controller expectations. Fault handling is simpler than newer retry-fault paths and may provide less recovery.

## Test/build signals
Build signals include successful references to SI register headers and firmware declarations. Runtime signals include MC firmware load success, GART enable, idle wait success, VM fault IRQ registration, correct VRAM type/size reporting, and stable suspend/resume and clock-gating transitions.
