# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc24.c

## Purpose
`soc24.c` provides common ASIC/IP-block support for SOC24/GC 12.0 devices. It handles VCN 5.0.0 codec reporting, register allowlist reads, reset policy, doorbells, clock/power gating, SR-IOV mailbox setup, RAS IRQ setup, and common block lifecycle.

## Important APIs/Data Structures
The exported `soc24_common_ip_block` points to `soc24_common_ip_funcs`. `soc24_asic_funcs` supplies BIOS ROM reads, allowlisted register reads, reset callbacks, xclk/memsize queries, doorbell initialization, reset-on-init checks, codec queries, BACO support, and stable-pstate updates. The codec tables describe AVC/HEVC/AV1 encode and AVC/HEVC/JPEG/VP9/AV1 decode for VCN 5.0.0.

## Control Flow
`soc24_common_early_init()` installs PCIe accessors, assigns `soc24_asic_funcs`, reads revision IDs, then switches on GC 12.0.0 or 12.0.1 to set clock-gating, power-gating, and external revision data. `soc24_common_late_init()` gets SR-IOV mailbox IRQs for VFs or enables NBIO ATHUB RAS IRQs for PFs, then enables the selfring doorbell aperture. Hardware init programs ASPM for dGPUs, initializes NBIO registers, remaps HDP, optionally initializes DF, and enables doorbells.

## Dependencies
The file uses AMDGPU core, NBIO, HDP, DF, LSDMA, DPM/BACO, GFX RLC, SR-IOV NV mailbox support, generated GC 12/MP 14 register headers, and shared SOC15 register macros.

## Integration Points
Device discovery or ASIC setup consumes `soc24_common_ip_block`. Register debug paths use `soc24_read_register()`. Reset recovery enters through `soc24_asic_reset()`. UMD stable pstate uses GFX RLC safe mode and perfmon clock-gating callbacks.

## Risks
The local source shows `soc24_asic_reset()` with a duplicated `switch (soc24_asic_reset_method(adev)) {` line, which is a direct compile risk unless hidden by local preprocessing or corrected elsewhere. `soc24_get_pcie_replay_count()` is a dummy returning zero, so sysfs replay counts are not meaningful. Unsupported GC IP versions return `-EINVAL` during early init. ASPM is intentionally skipped for APUs.

## Test/Build Signals
A compile of this file should catch the duplicated switch syntax if present in the active source. Runtime signals include successful VCN codec queries, doorbell setup, RAS IRQ get/put, DF hardware init, reset method logging, and clock/power gating calls for NBIO 6.3.1 and LSDMA 7.x.
