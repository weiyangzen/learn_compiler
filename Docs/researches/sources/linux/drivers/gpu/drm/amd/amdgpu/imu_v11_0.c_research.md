# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c

## Purpose

This file implements GFX11 IMU firmware handling and IMU-controlled RLC RAM programming for AMDGPU. It loads IMU microcode, optionally stages firmware for PSP loading, writes instruction/data RAM for direct loading, configures IMU setup/start registers, and programs ASIC-specific golden register settings into IMU RLC RAM.

## Important APIs/data structures

The exported API is `gfx_v11_0_imu_funcs`, a `struct amdgpu_imu_funcs` with `init_microcode`, `load_microcode`, `setup_imu`, `start_imu`, `program_rlc_ram`, and `wait_for_reset_status` callbacks.

Important helpers include `imu_v11_0_init_microcode`, `imu_v11_0_load_microcode`, `imu_v11_0_wait_for_reset_status`, `imu_v11_0_setup`, `imu_v11_0_start`, `program_imu_rlc_ram`, and `imu_v11_0_program_rlc_ram`. The main data structures are firmware headers (`struct imu_firmware_header_v1_0`), firmware table entries (`struct amdgpu_firmware_info`), and `struct imu_rlc_ram_golden` arrays for GFX11 register programming.

## Control flow

Initialization decodes the GC IP version into a firmware prefix, requests either normal or kicker IMU firmware, parses the IMU header, and either registers IRAM/DRAM firmware chunks for PSP loading or stores the firmware version for direct loading. Direct microcode loading writes IRAM then DRAM DWORDs through `regGFX_IMU_I_RAM_*` and `regGFX_IMU_D_RAM_*`.

Setup enables IMU C2PMSG access and debug-mode flags, then disables selected IMU features through scratch bits. Start clears `GFX_IMU_CORE_CTRL.CRESET`, optionally notifies DPM on APUs, and polls `regGFX_IMU_GFX_RESET_CTRL` until reset status bits are set. RLC RAM programming selects a golden array by GC IP version, delegates 11.0.3 programming to `imu_v11_0_3_program_rlc_ram`, writes a terminator, and marks RAM valid.

## Dependencies

Dependencies include Linux firmware loading, `amdgpu.h`, `amdgpu_imu.h`, `amdgpu_dpm.h`, `imu_v11_0_3.h`, GC 11.0.0 register headers, AMDGPU ucode helpers, PSP firmware loading state, DPM power-up integration, and GMC VRAM address fields used to patch golden settings.

## Integration points

This file integrates with the GFX block through `adev->gfx.imu` and `adev->gfx.imu_fw`, with PSP firmware loading via `adev->firmware.ucode`, with direct MMIO firmware writes, with DPM for APU IMU-triggered GFX power-up, and with version-specific RLC RAM setup for GFX 11.0.0, 11.0.2, and 11.0.3.

## Risks

Firmware filename selection must match GC IP version and kicker status. PSP firmware size accounting depends on correct IMU header sizes. RLC RAM golden settings include many hardware-sensitive register values and dynamic substitutions for AGP and VRAM ranges; incorrect values can break VM setup or power/reset behavior. Unsupported GC versions hit `BUG()`, so ASIC table selection must be exact.

## Test/build signals

Build signals include successful compilation with GC 11 register headers and linkage to `imu_v11_0_3_program_rlc_ram`. Runtime signals include firmware request success, correct PSP firmware table sizing, direct IRAM/DRAM loading when applicable, IMU reset-status polling completing before timeout, valid RLC RAM programming, and no GPU initialization failures on each supported GFX11 IP version.
