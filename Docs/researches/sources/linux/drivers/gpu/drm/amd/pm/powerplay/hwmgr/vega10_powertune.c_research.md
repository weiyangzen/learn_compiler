# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.c

## Purpose

`vega10_powertune.c` programs Vega10 power containment and DiDt/EDC power-transient controls. It owns large static register-configuration tables for shader-engine DiDt, SE/GC CAC, SE/GC EDC, PSM, and AVFS setup, then exposes entry points that initialize SMC power-tune defaults, enable or disable DiDt modes, set package power limits, and apply PowerControl overdrive percentages.

The file is not a generic policy layer. It translates already-populated `pp_hwmgr`, `vega10_hwmgr`, platform capability bits, registry mode selection, and PPT-derived TDP limits into direct register writes and SMC messages.

## Important APIs and Data Structures

Important exported functions are `vega10_enable_didt_config()`, `vega10_disable_didt_config()`, `vega10_initialize_power_tune_defaults()`, `vega10_set_power_limit()`, `vega10_enable_power_containment()`, `vega10_disable_power_containment()`, and `vega10_power_control_set_level()`.

The major local data structures are arrays of `struct vega10_didt_config_reg`. Each entry contains an offset, mask, shift, and value, with `0xFFFFFFFF` as the end marker. The arrays are grouped by block and mode: SE DiDt tuning/control/stall/weight tables, SE CAC tables, SE EDC stall/threshold/reset/control tables, GC DiDt/EDC tables, PSM SE/GC EDC tables, and AVFS PSM reset/init tables.

The key helper APIs are `vega10_program_didt_config_registers()` for indirect DIDT/GC_CAC/SE_CAC register spaces, `vega10_program_gc_didt_config_registers()` for direct MMIO registers, and `vega10_didt_set_mask()` for turning supported DiDt and EDC blocks on or off according to `PHM_PlatformCaps_*` bits.

## Control Flow

The DiDt enable path starts in `vega10_enable_didt_config()`. It checks `data->smu_features[GNLD_DIDT].supported`, selects an implementation from `data->registry_data.didt_mode`, programs the corresponding register tables, then enables the DIDT SMC feature bitmap and marks the feature enabled.

Mode 0 uses CAC-driven SE DiDt. Mode 2 uses PSM/GC DiDt. Mode 3 enables SE EDC. Modes 1, 4, and 5 enable the PSM/GC EDC sequence. Mode 6 programs a force-stall EDC path. The disable path mirrors this switch, resets masks/registers as needed, then disables the SMC feature bitmap.

Most SE-scoped enable helpers enter RLC safe mode, lock `grbm_idx_mutex`, iterate over `adev->gfx.config.max_shader_engines`, select each SE through `mmGRBM_GFX_INDEX`, program the relevant DIDT tables, restore broadcast indexing, unlock, update DiDt masks, and exit safe mode. GC/PSM helpers additionally program direct GC registers outside the per-SE loop.

Power containment initialization copies the PPT-derived `phm_tdp_table` into the SMC `PPTable_t`, sets default/current power limits, optionally enables PPT and TDC SMC features, and sends the package power limit when package power tracking is enabled. PowerControl computes the signed TDP adjustment from platform descriptor polarity and sends `PPSMC_MSG_OverDriveSetPercentage`.

## Dependencies

This file includes `hwmgr.h`, `vega10_hwmgr.h`, `vega10_smumgr.h`, `vega10_powertune.h`, `vega10_ppsmc.h`, `vega10_inc.h`, `pp_debug.h`, and `soc15_common.h`.

It depends on `pp_hwmgr` for device access, platform capabilities, power limits, and PPT data; `vega10_hwmgr` for registry settings, SMU feature descriptors, and the SMC state table; `phm_ppt_v2_information` and `phm_tdp_table` for thermal and power limits; and `PPTable_t` for the SMC-side table layout. Register access flows through `cgs_read_ind_register()`, `cgs_write_ind_register()`, `cgs_read_register()`, `cgs_write_register()`, `WREG32_SOC15()`, and field macros.

## Integration Points

`vega10_processpptables.c` populates `hwmgr->pptable` and its `tdp_table`; `vega10_initialize_power_tune_defaults()` consumes those values to fill `data->smc_state_table.pp_table`.

The hwmgr backend calls the exported power containment and DiDt functions during initialization, feature enable/disable, suspend/resume, or power-policy changes. The SMC integration points are `vega10_enable_smc_features()`, `smum_send_msg_to_smc_with_parameter()`, and SMC messages such as `PPSMC_MSG_ConfigureGfxDidt`, `PPSMC_MSG_SetPptLimit`, and `PPSMC_MSG_OverDriveSetPercentage`.

The direct hardware integration points are shader-engine selection through `mmGRBM_GFX_INDEX`, RLC safe mode bracketing, DIDT indirect register space, GC CAC/SE CAC indirect register spaces, and GC EDC/DIDT MMIO registers.

## Risks

The register tables are long and sentinel-terminated. A missing sentinel or incorrect offset/mask/shift tuple can produce uncontrolled register programming.

Several enable helpers accumulate errors in `result` but return `0` after the loop in some paths. That makes hardware programming failures harder to propagate to `vega10_enable_didt_config()`.

Safe-mode and `grbm_idx_mutex` ordering is critical. Any early return inside the locked/per-SE region would risk leaving shader-engine indexing or RLC state incorrect, so new edits should preserve the existing restore/unlock/exit pattern.

The code relies on platform capability bits and `didt_mode` being coherent with firmware support. Invalid combinations can select register sequences that the ASIC or firmware path does not expect.

`vega10_initialize_power_tune_defaults()` assumes `hwmgr->pptable` and `table_info->tdp_table` are already allocated and valid. Calling it before PPT initialization would dereference null state.

## Test and Build Signals

Build signals include successful compilation with the Vega10 hwmgr, SMC message identifiers, SOC15 register field macros, and PPT/SMC table types available. Prototype drift is caught through `vega10_powertune.h` consumers.

Runtime validation should show successful PPT/TDC feature enablement, stable power-limit programming, correct default `hwmgr->power_limit`, successful DiDt enable/disable for configured `didt_mode`, and no RLC safe-mode or GRBM index leakage after failures.

Useful focused checks are modes 0, 2, 3, 5, and 6; systems with different shader-engine counts; caps enabling/disabling SQ/DB/TD/TCP/DBR ramping and GCEDC/PSM; virtual-function paths where `hwmgr->not_vf` is false; and PowerControl adjustments with both polarity settings.
