# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/fiji_smumgr.c

## Purpose

This file implements the Fiji-specific PowerPlay SMU manager for AMDGPU SMU7-era hardware. It owns SMU firmware start, firmware-header discovery, SMC DPM table construction, PM fuse upload, AVFS setup, fan-table programming, memory timing programming, multimedia DPM table updates, and runtime DPM profile updates for Fiji.

The file is wired into the PowerPlay framework through `const struct pp_smumgr_func fiji_smu_funcs`, whose callbacks expose Fiji behavior to the common hardware manager layer.

## Important APIs/Data Structures

- `fiji_smu_funcs`: public callback table for the Fiji SMU manager. Important entries include `smu_init`, `start_smu`, `process_firmware_header`, `init_smc_table`, `update_sclk_threshold`, `thermal_setup_fan_table`, `thermal_avfs_enable`, `populate_all_graphic_levels`, `populate_all_memory_levels`, `initialize_mc_reg_table`, `is_hw_avfs_present`, and `update_dpm_settings`.
- `struct fiji_smumgr`: private backend stored in `hwmgr->smu_backend`; contains common `smu7_smumgr` addresses, the Fiji `SMU73_Discrete_DpmTable`, ULV settings, PM fuse table, and power-tune defaults.
- `fiji_power_tune_data_set_array`: default PowerTune fuse values selected from the PPTable CAC/DTP dataset ID.
- `avfs_graphics_level`: fixed AVFS graphics-level table copied into SMC SRAM before AVFS BTC.
- Clock-stretcher tables: `fiji_clock_stretcher_lookup_table`, `fiji_clock_stretcher_ddt_table`, and `fiji_clock_stretch_amount_conversion` drive CKS register and SMC table programming.
- SMC table population helpers build `SMU73_Discrete_DpmTable` substructures for graphics, memory, ACPI, UVD, VCE, ACP, link, ULV, voltage, BAPM, VR, and thermal fields.

## Control Flow

Initialization starts in `fiji_smu_init`, which allocates `struct fiji_smumgr`, stores it in `hwmgr->smu_backend`, and delegates common setup to `smu7_init`.

SMU startup is handled by `fiji_start_smu`. If SMC RAM is not already running and the instance is not a virtual function, it selects either protected or non-protected startup based on `SMU_FIRMWARE.SMU_MODE`. The non-protected path waits for boot, clears flags, resets the SMC, uploads firmware through `smu7_upload_smu_firmware_image`, programs the start jump, starts the clock, releases reset, and waits for firmware interrupts. The protected path also uploads firmware, sets `AUTO_START`, sends `PPSMC_MSG_Test`, checks `SMU_PASS`, and waits for firmware initialization. After startup, AVFS initialization may run; failure disables `hwmgr->avfs_supported`. The function then reads `SoftRegisters` from the firmware header and requests SMU firmware loading through `smu7_request_smu_load_fw`.

Firmware-header processing is separate in `fiji_process_firmware_header`. It reads the SMC firmware header for DPM table, soft registers, MC register table, fan table, MC arbitration table, and version addresses, then stores those offsets in `smu7_data` and `hwmgr->microcode_version_info`.

`fiji_init_smc_table` is the main DPM table builder. It selects PowerTune defaults, optionally fills CAC voltage data, sets system flags, populates ULV, PCIe link, graphics, memory, ACPI, VCE, ACP, memory timing, UVD, boot, initial state, BAPM, clock stretcher, VR configuration, GPIO, thermal, and SMIO fields. It then converts host-endian fields to SMC format, uploads the DPM table body, initializes the MC arbitration index, uploads PM fuses, and sends LED DPM configuration.

Graphics DPM population flows through `fiji_populate_all_graphic_levels`, which calls `fiji_populate_single_graphic_level` for each SCLK entry. That path calculates PLL fields from AtomBIOS, resolves voltage from SCLK dependency tables, applies activity/hysteresis/profile settings, sets deep-sleep divider IDs, assigns display watermarks, maps SCLK levels to PCIe levels, and uploads the full graphics-level array to SMC SRAM.

Memory DPM population follows the same pattern through `fiji_populate_all_memory_levels` and `fiji_populate_single_memory_level`. It resolves VDDC/VDDCI/MVDD from MCLK dependency tables, sets throttling/activity/hysteresis, decides stutter enablement from display/UVD/register state, computes memory PLL divider and frequency-range fields, sets watermarks, and uploads the memory-level array.

Runtime update paths include `fiji_update_sclk_threshold`, which uploads a low-SCLK interrupt threshold and refreshes memory timings when SCLK or MCLK DPM tables changed; `fiji_update_smc_table`, which patches UVD/VCE boot levels and enabled masks; and `fiji_update_dpm_settings`, which freezes SCLK/MCLK DPM, patches activity and hysteresis fields directly in SMC SRAM, then unfreezes DPM.

## Dependencies

The file depends heavily on common SMU7 and PowerPlay helpers:

- SMU SRAM/register helpers: `smu7_read_smc_sram_dword`, `smu7_write_smc_sram_dword`, `smu7_copy_bytes_to_smc`, `smu7_upload_smu_firmware_image`, `smu7_request_smu_load_fw`, `smu7_reload_firmware`, `smu7_send_msg_to_smc`, `smu7_send_msg_to_smc_with_parameter`.
- Hardware register access through `cgs_read_register`, `cgs_write_register`, `cgs_read_ind_register`, `cgs_write_ind_register`, and `PHM_*` field macros.
- AtomBIOS helpers for PLLs, spread spectrum, GPIO/pin assignment, voltage tables, DRAM timings, efuse, and reference clocks.
- PowerPlay tables and state from `hwmgr->pptable`, `hwmgr->backend`, `hwmgr->dyn_state`, `hwmgr->thermal_controller`, and `hwmgr->display_config`.
- Fiji/SMU73 firmware layout from `smu73_discrete.h`, `fiji_ppsmc.h`, and SMU/GMC/BIF/DCE/GFX register headers.

## Integration Points

- The PowerPlay framework calls into this file through `fiji_smu_funcs`.
- `hwmgr->smu_backend` must point to `struct fiji_smumgr`; most callbacks cast it directly.
- `hwmgr->backend` must point to `struct smu7_hwmgr`; DPM tables, clock registers, voltage tables, profile settings, feature flags, and boot state are read from it.
- Firmware-header offsets populate `smu7_data->dpm_table_start`, `soft_regs_start`, `mc_reg_table_start`, `fan_table_start`, and `arb_table_start`; later table uploads depend on those offsets being valid.
- AVFS integrates with hardware efuse detection through `fiji_is_hw_avfs_present`, with SMU SRAM table patching in `fiji_setup_graphics_level_structure`, power-virus setup through `smu7_setup_pwr_virus`, BTC through `PPSMC_MSG_PerformBtc`, and enablement through `PPSMC_MSG_EnableAvfs`.
- Fan control integrates with the thermal controller, `CG_FDO_CTRL1`, `CG_MULT_THERMAL_CTRL`, SMC fan table SRAM, and Fiji-specific `PPSMC_MSG_SetFanMinPwm`/`PPSMC_MSG_SetFanSclkTarget` messages.

## Risks

- The dependency-voltage fallback paths contain index-sensitive logic; the max-SCLK path references `dep_table->entries[i]` in branches after the loop where `i == count`, which is fragile if those branches execute.
- Many SMC table writes assume firmware-header offsets were successfully discovered and that table layouts match `SMU73_*` structures exactly.
- Direct SMC SRAM patching in `fiji_update_dpm_settings`, UVD updates, and VCE updates relies on manual alignment and field insertion; layout drift would corrupt adjacent fields.
- Clock-stretcher programming combines efuse-derived RO calculations, hard-coded lookup tables, platform caps, and direct `PWR_CKS_CNTL` writes. Unsupported PPTable stretch amounts disable the cap and fail the population path.
- Several calculations divide by table-derived temperature, frequency, or fan differences without local zero checks, so invalid PPTable or thermal inputs can trigger bad arithmetic.
- Hardware startup paths use register polling and SMU messages; failed firmware boot, missing interrupts, VF constraints, or incorrect protected-mode detection can prevent later table setup.

## Test/Build Signals

- Compile coverage should include this file with the AMDGPU PowerPlay SMU7/Fiji configuration enabled and should catch missing `SMU73_*` field names, callback prototype drift, and register macro availability.
- Firmware-load smoke signals are successful `fiji_start_smu`, valid `fiji_process_firmware_header`, and no assertion from DPM table upload or PM fuse upload.
- Runtime validation signals include `fiji_is_dpm_running` returning true after initialization, successful fan-table upload when microcode fan control is enabled, successful AVFS enable only when `hwmgr->avfs_supported` remains true, and successful SCLK/MCLK profile updates without SMC message failures.
- Table-population tests should exercise PPTable variants with and without PCIe tables, OD-enabled SCLK/MCLK dependencies, clock stretcher enabled/disabled, ULV enabled/disabled, MVDD controlled/static, and no-fan boards.
