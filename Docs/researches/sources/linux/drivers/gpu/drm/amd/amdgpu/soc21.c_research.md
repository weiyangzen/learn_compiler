# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc21.c

## Purpose
`soc21.c` implements common ASIC/IP-block glue for SOC21-family AMD GPUs with GC 11.x and related VCN 4.x/5.3 capabilities. It configures ASIC callbacks, video capabilities, doorbells, reset policy, SR-IOV mailbox handling, RAS IRQ setup, and clock/power gating.

## Important APIs/Data Structures
The exported block is `soc21_common_ip_block`, backed by `soc21_common_ip_funcs`. `soc21_asic_funcs` supplies ASIC callbacks for BIOS reads, register allowlist reads, reset, xclk, doorbells, BACO support, codec queries, and UMD stable pstate. Static codec tables cover VCN 4.0.0 variants, SR-IOV-adjustable codec arrays, and VCN 5.3.0.

## Control Flow
`soc21_common_early_init()` installs NBIO register remapping, PCIe indirect accessors, DIDT accessors, and the ASIC function table. It then switches on GC IP version to set clock-gating flags, power-gating flags, and external revision IDs. `soc21_common_late_init()` gets SR-IOV mailbox IRQs and updates host-controlled codec tables for VFs, or enables NBIO ATHUB RAS IRQs for PFs. Hardware init programs ASPM, initializes NBIO registers, optionally remaps HDP, and enables doorbells. Suspend/fini disables doorbells and releases mailbox/RAS IRQs.

## Dependencies
The file depends on AMDGPU core, ATOMBIOS, PSP/SMU/DPM, NBIO, HDP, LSDMA, SR-IOV NV mailbox support, generated GC 11 and MP 13 register headers, and shared SOC15 register macros.

## Integration Points
Device setup consumes `soc21_common_ip_block`. Debug register reads use the SOC21 allowlist. Reset recovery enters via `soc21_asic_reset()`. SR-IOV video capability reporting is updated through `amdgpu_virt_update_sriov_video_codec()`. Stable pstate changes coordinate with GFX RLC safe mode and perfmon MCGC.

## Risks
Codec reporting depends on VCN harvesting and SR-IOV AV1 support, so stale host data can misreport capabilities. Reset method selection is IP-version-specific and currently ignores PCI reset unless forced through an unsupported path. Clock/power gating assumes NBIO/HDP/LSDMA function pointers are valid for selected versions. Unsupported GC IP versions fail early init with `-EINVAL`.

## Test/Build Signals
Build coverage should compile the function table and generated register names. Runtime signals include successful codec queries, SR-IOV mailbox IRQ get/put, RAS IRQ enable/disable, suspend/resume reset detection using MP0 sign-of-life registers, and clock/power gating state transitions.
