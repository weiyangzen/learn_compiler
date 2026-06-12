# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v11_0.c

## Purpose
`psp_v11_0.c` implements PSP v11 callbacks for Vega20, Navi, Arcturus, VanGogh, and related chips. It covers firmware selection, bootloader component loading, ring management, mode1 reset, memory training, USB-C PD firmware operations, and bootloader readiness waits.

## Important APIs/Data Structures
The exported API is `psp_v11_0_set_psp_funcs`. `psp_v11_0_funcs` wires firmware init, bootloader loads for KDB/SPL/SYSDRV/SOS, ring create/stop/destroy, mode1 reset, memory training, ring write-pointer access, USB-C PD load/read, and bootloader wait. Important state is in `struct psp_context`, especially `kdb`, `spl`, `sys`, `sos`, `km_ring`, `mem_train_ctx`, `fw_pri_mc_addr`, and firmware descriptors. The implementation uses C2PMSG mailboxes 35, 36, 64, 67, 69-71, 81, and SR-IOV mailboxes 101-103.

## Control Flow
Microcode init switches on MP0 IP version and loads SOS, ASD, TA, or TOC combinations; some versions clear secure-display firmware size. Bootloader component loading first checks the SOS sign-of-life register, waits for bootloader readiness, copies firmware to PSP-visible memory, writes the 1 MB-aligned address to C2PMSG_36, writes the bootloader command to C2PMSG_35, and waits again. Ring creation branches for SR-IOV VFs: VF mode stops the GPCOM ring and uses C2PMSG_101-103, while host mode waits for SOS ready and uses C2PMSG_64/69/70/71. Memory training derives operations from cached signatures, may run long training with bottom-VRAM save/restore, saves or restores training data through `amdgpu_device_vram_access`, and sends short or long training messages. USB-C PD firmware loading passes an LFB address and polls up to 240 seconds.

## Dependencies
The file depends on Linux firmware, module, vmalloc, and DRM device-enter helpers; AMDGPU PSP, RAS, ucode, SOC15, MP, GC, SDMA, NBIO, and OSS register headers; and common functions such as `psp_wait_for`, `psp_copy_fw`, `psp_init_*_microcode`, `amdgpu_device_vram_access`, and `amdgpu_device_flush_hdp`.

## Integration Points
It is consumed by common PSP initialization through `psp->funcs`. It integrates with firmware packaging through many `MODULE_FIRMWARE` declarations, with SR-IOV via `amdgpu_sriov_vf`, with reset flows through `.mode1_reset`, with memory training state through `psp_memory_training_context`, and with USB-C PD management through `.load_usbc_pd_fw` and `.read_usbc_pd_fw`.

## Risks
Many branches are IP-version-specific; a missing version case calls `BUG()`. Long memory training temporarily copies from and restores visible VRAM bottom memory, so incorrect aperture state or size checks can corrupt VRAM or fail reset/resume. The wait loops depend on firmware mailbox bits and timeouts; bootloader or USB-C PD delays can produce long hangs or `-ETIME`. VF and PF paths use different mailbox registers and write-pointer storage.

## Test/Build Signals
Build signals include successful compile against all referenced register headers and firmware enum definitions. Runtime signals include successful firmware request/load, bootloader waits completing, ring test traffic passing through common PSP code, memory training counter increments, USB-C PD version reads, and reset flows reporting mode1 success or explicit failure.
