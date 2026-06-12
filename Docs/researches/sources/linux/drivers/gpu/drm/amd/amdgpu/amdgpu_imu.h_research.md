# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_imu.h

## Purpose
`amdgpu_imu.h` declares the interface for AMDGPU IMU support, including microcode loading, setup, RLC RAM programming, compute partition switching, and MCM address lookup initialization.

## Important APIs/Data Structures
- `enum imu_work_mode` distinguishes `DEBUG_MODE` and `MISSION_MODE`.
- `struct amdgpu_imu_funcs` provides callbacks for `init_microcode`, `load_microcode`, `setup_imu`, `start_imu`, `program_rlc_ram`, `wait_for_reset_status`, `switch_compute_partition`, and `init_mcm_addr_lut`.
- `struct imu_rlc_ram_golden` describes golden RLC RAM entries with HW IP, instance, segment/base index, register, data, and address mask.
- `IMU_RLC_RAM_GOLDEN_VALUE` helps create golden entries from register macros.
- `struct amdgpu_imu` stores the callback table and current work mode.

## Control Flow
The header has no implementation. ASIC code fills `amdgpu_imu_funcs`, then GFX initialization or partition-switching code calls through those callbacks to load/start IMU firmware and program RLC RAM state.

## Dependencies
It assumes AMDGPU device and register macro definitions are available to includers. The golden-entry macro depends on `*_HWIP` and `*_BASE_IDX` naming conventions.

## Integration Points
`struct amdgpu_gfx` embeds `struct amdgpu_imu`, tying IMU functionality to graphics initialization, RLC interaction, and compute partition changes. The callback interface is a boundary between common GFX code and generation-specific IMU firmware/register programming.

## Risks
Callbacks are optional only by convention; callers must avoid dereferencing absent function tables. Formatting uses spaces differently than much AMDGPU code, but the semantic risk is callback correctness. Partition switching must coordinate IMU, XCP, and GFX state consistently.

## Test/Build Signals
Build signals include register macro availability for golden table initializers and callback signature compatibility. Runtime signals include successful IMU microcode load/start, reset-status waits, RLC RAM programming, and compute partition switch behavior.
