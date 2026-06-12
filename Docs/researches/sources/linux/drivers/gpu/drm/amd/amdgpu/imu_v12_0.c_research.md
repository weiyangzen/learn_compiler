# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c

## Purpose

This file implements GFX12.0 IMU support for AMDGPU. It handles IMU firmware request/staging, direct IRAM/DRAM loading, IMU setup/start, reset-status polling, and RLC RAM golden programming for GC 12.0.0/12.0.1-class hardware.

## Important APIs/data structures

The exported callback table is `gfx_v12_0_imu_funcs`, containing `init_microcode`, `load_microcode`, `setup_imu`, `start_imu`, `program_rlc_ram`, and `wait_for_reset_status`.

Important helpers include `imu_v12_0_init_microcode`, `imu_v12_0_load_microcode`, `imu_v12_0_wait_for_reset_status`, `imu_v12_0_setup`, `imu_v12_0_start`, `program_imu_rlc_ram_old`, `imu_v12_0_grbm_gfx_index_remap`, `imu_v12_init_gfxhub_settings`, `program_imu_rlc_ram`, and `imu_v12_0_program_rlc_ram`. The main static data is `imu_rlc_ram_golden_12_0_1`.

## Control flow

Firmware init decodes the GC IP version, requests normal or kicker IMU firmware, records the firmware version, and registers IMU I/D firmware entries when PSP loading is active. Direct loading writes the firmware's IRAM and DRAM segments into IMU RAM registers and writes the firmware version as the final RAM address.

Setup enables C2PMSG access and, in debug mode, sets debug and scratch flags. Start clears IMU core reset, performs APU DPM power-up notification if needed, and polls reset status. RLC RAM programming sets the RLC RAM index, selects supported 12.0.x versions, currently falls back to `program_imu_rlc_ram_old` because the local dynamic data pointer path is initialized as invalid, writes a terminator, and marks RAM valid.

## Dependencies

Dependencies include Linux firmware APIs, `amdgpu.h`, `amdgpu_imu.h`, `amdgpu_dpm.h`, GC 12.0.0 register headers, MMHUB 4.1.0 offsets, SOC15 helpers, PSP firmware loading state, DPM, and live MMHUB/GMC aperture registers for GFXHUB setting substitution.

## Integration points

The callback table is consumed by GFX12 setup code. The file integrates with PSP firmware staging, direct MMIO firmware loading, APU power management, MMHUB/GFXHUB address synchronization, and IMU RLC RAM programming used during graphics initialization.

## Risks

Firmware name selection must match GC IP and kicker state. `imu_v12_0_program_rlc_ram` contains a disabled dynamic array path (`r = -EINVAL`, `data = NULL`, `size = 0`) and always uses the old golden-table path unless changed, so future modifications must be careful. GRBM GFX index remapping and MMHUB-derived VM settings are hardware-sensitive. Unsupported GC versions call `BUG()`.

## Test/build signals

Build signals include successful compilation with GC 12.0/MMHUB 4.1 headers and linkage of `gfx_v12_0_imu_funcs`. Runtime signals include firmware request success for `gc_12_0_0` and `gc_12_0_1` variants, IMU reset completion before timeout, valid RLC RAM programming, correct VM aperture values, and successful GFX initialization on PSP and direct firmware loading paths.
