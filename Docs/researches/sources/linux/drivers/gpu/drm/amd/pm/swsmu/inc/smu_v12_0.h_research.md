# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v12_0.h

## Purpose
This header declares the compact shared SMU 12.0 interface. It exposes MP aperture constants and helper prototypes for firmware status, media/SDMA power gating, GFX CGPG/GFXOFF control, SMC table cleanup/defaults, mode2 reset, soft frequency limits, driver table location, VBIOS boot values, and message-control setup.

## Important APIs/Data Structures
- Aperture constants: `MP0_Public`, `MP0_SRAM`, `MP1_Public`, and `MP1_SRAM`.
- Power gating helpers: `smu_v12_0_powergate_sdma`, `smu_v12_0_powergate_vcn`, and `smu_v12_0_powergate_jpeg`.
- Graphics helpers: `smu_v12_0_set_gfx_cgpg`, `smu_v12_0_get_gfxoff_status`, and `smu_v12_0_gfx_off_control`.
- Table and reset helpers: `smu_v12_0_fini_smc_tables`, `smu_v12_0_set_default_dpm_tables`, `smu_v12_0_mode2_reset`, and `smu_v12_0_set_driver_table_location`.

## Control Flow
The file is declarative. SMU 12 board code supplies a message map and calls these helpers through its `pptable_funcs` during init, suspend/resume, power gating, reset, and DPM limit operations.

## Dependencies
- Includes `amdgpu_smu.h`.
- Prototypes are conditional on `SWSMU_CODE_LAYER_L2` or `SWSMU_CODE_LAYER_L3`.
- Uses `smu_context`, `smu_clk_type`, and `cmn2asic_msg_mapping`.

## Integration Points
- Bridges SMU 12 board-specific PPT code to common SMU control routines.
- The message-control setup uses `smu_types.h` common message IDs and a version-specific map.
- Media block power-gating hooks are likely called by AMDGPU power-management paths outside this header.

## Risks
- Small interface surface means board-specific code may need to handle unsupported operations itself.
- Conditional declarations can hide missing prototypes if includers do not define the expected code-layer macro.
- Frequency limit semantics depend on firmware support for the provided clock type.

## Test/Build Signals
- Header-only declaration file; compile and link coverage comes from SMU 12 implementations.
- Runtime mailbox status from power-gating and mode2 reset helpers is the practical validation signal.
