# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c

## Purpose

This file implements a narrower GFX12.1 IMU support layer focused on firmware loading across multiple XCC instances and compute partition support. Unlike v12.0, it does not provide setup/start/RLC RAM callbacks in its function table.

## Important APIs/data structures

The exported callback table is `gfx_v12_1_imu_funcs`, with `init_microcode`, `load_microcode`, `switch_compute_partition`, and `init_mcm_addr_lut`. Internal helpers are `imu_v12_1_init_microcode`, `imu_v12_1_xcc_load_microcode`, `imu_v12_1_load_microcode`, `imu_v12_1_switch_compute_partition`, and `imu_v12_1_init_mcm_addr_lut`.

Firmware parsing uses `struct imu_firmware_header_v1_0`, firmware staging uses `struct amdgpu_firmware_info`, and multi-XCC loading uses `NUM_XCC(adev->gfx.xcc_mask)` plus `GET_INST(GC, xcc_id)`.

## Control flow

Initialization decodes the GC IP version, requests the normal IMU firmware, records the firmware version, and registers IRAM/DRAM chunks for PSP loading when needed. Loading checks that firmware exists, computes the number of XCCs, and writes the same IRAM/DRAM payload into each XCC instance by calling `imu_v12_1_xcc_load_microcode`.

Compute partition switching calls `psp_spatial_partition` when PSP functions are available, using total XCC count divided by requested XCCs per partition, then updates `adev->gfx.num_xcc_per_xcp`. MCM address LUT initialization is currently a stub.

## Dependencies

Dependencies include Linux firmware APIs, `amdgpu.h`, `amdgpu_imu.h`, `amdgpu_dpm.h`, GC 12.1.0 register headers, MMHUB 4.2.0 offsets, AMDGPU ucode helpers, PSP spatial partition support, XCC mask helpers, and SOC15 instance-aware register writes.

## Integration points

The file integrates with GFX12.1 firmware initialization, PSP firmware staging, direct per-XCC IMU RAM loading, and compute partition management. It is selected through `imu_v12_1.h` by GFX/IP setup code for GC 12.1-class devices.

## Risks

The firmware prefix buffer is shorter than v12.0's and must remain large enough for decoded names. Loading assumes the same IMU image applies to every XCC and that `NUM_XCC(adev->gfx.xcc_mask)` matches available GC instances. Partition switching depends on a PSP interface noted as TODO, and no validation is visible for invalid `num_xccs_per_xcp` divisors. The MCM address LUT hook is not implemented.

## Test/build signals

Build signals include compilation with GC 12.1/MMHUB 4.2 headers and linkage of PSP partition calls. Runtime signals include firmware request success, successful per-XCC IMU RAM writes for all XCCs in the mask, correct PSP spatial partition requests, updated `num_xcc_per_xcp`, and no firmware-load failure on multi-XCC devices.
