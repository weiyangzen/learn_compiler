# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.c

## Purpose

This file implements SMU7 PowerTune support for selected AMD GPU families, primarily Polaris and Vega M. It programs static GPU power-tuning register tables, enables or disables DIDT ramping blocks, controls SMC CAC, and manages power containment features such as TDC limits and package power limits.

## Important APIs/Data Structures

- Public entry points declared by the matching header are `smu7_enable_smc_cac`, `smu7_disable_smc_cac`, `smu7_enable_power_containment`, `smu7_disable_power_containment`, `smu7_set_power_limit`, `smu7_power_control_set_level`, `smu7_enable_didt_config`, and `smu7_disable_didt_config`.
- `struct gpu_pt_config_reg` tables encode register offset, mask, shift, value, and target register space. The file defines GCCAC and DIDT programming tables for Polaris10, Polaris11, Polaris12, Polaris11 kicker revisions, and Vega M.
- `DIDTBlock_Info` and `Polaris11_DIDTBlock_Info` define the DIDT block-function mask sent to the SMC after per-block register programming.
- `struct smu7_hwmgr` backend fields used here include `cac_enabled`, `power_containment_features`, `enable_tdc_limit_feature`, `enable_pkg_pwr_tracking_feature`, and the current power-containment bitmap.
- `struct phm_ppt_v1_information` and `struct phm_cac_tdp_table` provide CAC/TDP limits from the PowerPlay table or dynamic state depending on `hwmgr->pp_table_version`.

## Control Flow

- DIDT setup starts in `smu7_enable_didt_config`. If any ramping capability is set, the function enters GFX RLC safe mode, locks `grbm_idx_mutex`, iterates shader engines by programming `mmGRBM_GFX_INDEX`, and applies the chip-specific GCCAC and DIDT register tables through `smu7_program_pt_config_registers`.
- `smu7_program_pt_config_registers` walks a sentinel-terminated config table. For each row it reads from SMC, DIDT, GC CAC, or direct MMIO space, applies the mask/shift/value update plus any cached value, then writes the result back to the same address space.
- After tables are programmed, `smu7_enable_didt` writes DIDT enable bits for SQ, DB, TD, and TCP only if the corresponding platform caps are present. On enable it sends `PPSMC_MSG_Didt_Block_Function` with the computed block mask.
- Polaris11 has extra SMC steps: enable or disable DPM DIDT, and conditionally enable MC blackout based on ASIC revision or efuse bit 547.
- CAC control is straightforward: `smu7_enable_smc_cac` and `smu7_disable_smc_cac` send `PPSMC_MSG_EnableCac` or `PPSMC_MSG_DisableCac` when the CAC platform cap is present and update `data->cac_enabled`.
- Power containment setup clears the feature bitmap, selects the CAC TDP table, enables TDC and package-power tracking through SMC messages, initializes `hwmgr->default_power_limit` and `hwmgr->power_limit`, then calls `smu7_set_power_limit`.
- `smu7_power_control_set_level` derives the requested target TDP from `platform_descriptor.TDPAdjustment` and sends it with `PPSMC_MSG_OverDriveSetTargetTdp`.

## Dependencies

- The file depends on SMU messaging helpers from `smumgr.h`, hardware-manager state from `hwmgr.h` and `smu7_hwmgr.h`, register-field and ASIC helpers from `smu7_common.h`, and PowerPlay debug/assertion macros from `pp_debug.h`.
- It calls AMDGPU core functions such as `amdgpu_gfx_rlc_enter_safe_mode`, `amdgpu_gfx_rlc_exit_safe_mode`, and uses `adev->grbm_idx_mutex`.
- Register access depends on CGS helpers such as `cgs_read_register`, `cgs_write_register`, `cgs_read_ind_register`, `cgs_write_ind_register`, and `CGS_WREG32_FIELD_IND`.
- Chip and revision checks depend on `hwmgr->chip_id`, PCI device/revision fields, and macros such as `ASICID_IS_P21` and `ASICID_IS_P31`.

## Integration Points

- Higher-level SMU7 hardware-manager code calls these functions during ASIC setup, DPM enable/disable, overdrive power-limit updates, and teardown.
- The SMC firmware is the main integration peer. Most user-visible behavior is the result of SMC messages rather than return values alone.
- PowerPlay table parsing must populate CAC/TDP data before power containment can be enabled. If the table version is not `PP_TABLE_V1`, the file expects `hwmgr->dyn_state.cac_dtp_table`.
- DIDT programming changes per-shader-engine hardware state and uses GRBM indexing, so it integrates with GFX safe-mode and global GRBM-index locking.

## Risks

- The register config tables are large chip-specific constants. A bad mask, shift, value, register space, or sentinel can silently misprogram power hardware.
- `smu7_enable_didt_config` has an error path that must always unlock `grbm_idx_mutex` and exit RLC safe mode. Any future early return inside the locked region would be dangerous.
- Several SMC calls convert assertion failures into `result = -1` or return the firmware result. Callers need to treat nonzero as hardware setup failure, not a recoverable cosmetic error.
- Package power limits are shifted by eight bits in `smu7_set_power_limit`; unit mismatches with table values or user-adjusted values would directly affect throttling behavior.
- Polaris11 special handling depends on PCI revision and efuse data. Incorrect classification can enable or disable MC blackout workarounds on the wrong boards.

## Test/Build Signals

- Build signal: this file must compile with the SMU7 register definitions, `struct gpu_pt_config_reg`, SMU message IDs, and PowerPlay table structures available.
- Setup signal: successful `smu7_enable_didt_config` should enter and exit RLC safe mode cleanly and return zero after chip-specific table programming.
- Firmware signal: SMC messages such as `PPSMC_MSG_Didt_Block_Function`, `PPSMC_MSG_EnableCac`, `PPSMC_MSG_TDCLimitEnable`, and `PPSMC_MSG_PkgPwrSetLimit` must return success for the corresponding feature to be active.
- Runtime signal: power-limit changes should update `hwmgr->power_limit` and result in a successful `PPSMC_MSG_PkgPwrSetLimit` only when `POWERCONTAINMENT_FEATURE_PkgPwrLimit` is set.
