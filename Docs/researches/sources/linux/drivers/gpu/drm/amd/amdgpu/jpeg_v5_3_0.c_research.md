# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.c

## Purpose
This file implements JPEG v5.3.0 for AMDGPU. Unlike the v5.0.x implementations, it is a single-instance, single-ring path with explicit clock-gating, static power-gating, dynamic power-gating mode, PSP SRAM update support, and a simpler interrupt map.

## Important APIs/data structures
The exported IP descriptor is `jpeg_v5_3_0_ip_block`. IP lifecycle callbacks live in `jpeg_v5_3_0_ip_funcs`, and the decode ring uses `jpeg_v5_3_0_dec_ring_vm_funcs`. The ring table supplies local pointer get/set functions, common JPEG v4.0.3 packet emit helpers, command submission parsing through `amdgpu_jpeg_dec_parse_cs`, and a reset hook that restarts the JPEG block. DPG programming uses `ADD_SOC24_JPEG_TO_DPG_SRAM`, `WREG32_SOC24_JPEG_DPG_MODE`, and the symbolic `vcnip*` constants from the header.

## Control flow
`early_init` forces `num_jpeg_inst = 1` and `num_jpeg_rings = 1`, then installs ring and IRQ functions. `sw_init` registers the JPEG decode interrupt, runs common JPEG setup, configures a doorbell-backed ring, initializes pitch register mappings, and creates sysfs reset masks. `hw_init` programs the NBIO doorbell range and skips the ring test when JPEG DPG is enabled because pause DPG is not implemented. Power ungate calls `jpeg_v5_3_0_start`; it enables DPM JPEG if needed, then either enters DPG start or disables power gating, disables clock gating, programs tiling/JMI/interrupt/ring registers, and sets the ring write pointer. Power gate reverses those steps and disables DPM JPEG.

## Dependencies
The implementation depends on AMDGPU core/JPEG/PM helpers, SOC15 accessors, VCN 5.3.0 generated offsets and masks, VCN 5.0 IRQ source IDs, JPEG v4.0.3 emit helpers, and JPEG v2.0 constants for pitch offsets.

## Integration points
It integrates with common JPEG software lifecycle, ring initialization, sysfs reset mask handling, NBIO doorbell ranges, DPM JPEG enable/disable, PSP DPG SRAM update through `amdgpu_jpeg_psp_update_sram`, and fence processing for `VCN_5_0__SRCID__JPEG_DECODE`.

## Risks
The DPG path intentionally skips the ring test, reducing runtime validation when DPG is enabled. `ring_reset` calls `amdgpu_ring_reset_helper_begin` and then can return early on stop/start failures without calling the helper end path, which may be important to audit. DPG indirect SRAM programming depends on exact `vcnip*` offsets and PSP size-workaround NOP behavior. `hw_fini` only gates if `regUVD_JRBC0_UVD_JRBC_STATUS` reads nonzero, so status register behavior affects shutdown.

## Test/build signals
Build signals include successful compilation against VCN 5.3.0 headers and SOC24 DPG macros. Runtime signals include successful non-DPG ring test, correct doorbell write-pointer updates through `ring->wptr_cpu_addr`, decode fence processing, clean DPM JPEG toggling, and correct PSP SRAM update when indirect DPG is selected.
