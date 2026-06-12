# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_2_ppt.c

## Purpose

This file is the SMU 14.0.2 power-play table implementation for the AMDGPU SWSMU layer. It binds SMU 14.0.2 firmware message IDs, clock IDs, feature IDs, table IDs, power-source IDs, and workload IDs to common SMU abstractions, then supplies a `pptable_funcs` implementation for initialization, metrics, sensors, dynamic power management, overdrive, fan/I2C control, power limits, BACO/MACO entry, and reset handling.

The implementation is device-specific glue around common SMU 14 helpers. It owns SMU 14.0.2 table allocation and interpretation, while delegating common firmware loading, feature enablement, IRQ registration, DPM messaging, BACO state operations, and general clock limit messages to `smu_v14_0` and `smu_cmn`.

## Important APIs and Data Structures

The public entry point is `smu_v14_0_2_set_ppt_funcs(struct smu_context *smu)`. It installs `smu_v14_0_2_ppt_funcs`, the clock/feature/table/power/workload maps, the SMU driver interface version, and message-control register layout.

The core function table is `smu_v14_0_2_ppt_funcs`. Important callbacks include `init_smc_tables`, `setup_pptable`, `set_default_dpm_table`, `read_sensor`, `emit_clk_levels`, `force_clk_levels`, `update_pcie_parameters`, `get_gpu_metrics`, `set_default_od_settings`, `restore_user_od_settings`, `od_edit_dpm_table`, `get_power_limit`, `set_power_limit`, `get_power_profile_mode`, `set_power_profile_mode`, `baco_enter`, `baco_exit`, `mode1_reset`, `mode2_reset`, `enable_gfx_features`, `set_mp1_state`, and `set_df_cstate`.

The file works heavily with `struct smu_context`, `struct smu_table_context`, `struct smu_dpm_context`, `struct smu_14_0_dpm_context`, `struct smu_14_0_2_powerplay_table`, `PPTable_t`, `SkuTable_t`, `CustomSkuTable_t`, `SmuMetricsExternal_t`, `SmuMetrics_t`, `OverDriveTableExternal_t`, `OverDriveTable_t`, `Watermarks_t`, `SwI2cRequest_t`, `DpmActivityMonitorCoeffIntExternal_t`, and `EccInfoTable_t`.

Static mapping tables are a major API surface: `smu_v14_0_2_message_map`, `smu_v14_0_2_clk_map`, `smu_v14_0_2_feature_mask_map`, `smu_v14_0_2_table_map`, `smu_v14_0_2_pwr_src_map`, `smu_v14_0_2_workload_map`, and `smu_v14_0_2_throttler_map`. These translate common driver enums into firmware-specific IDs and shape every later call to `smu_cmn_send_smc_msg*()` or `smu_cmn_update_table()`.

## Control Flow

Initialization begins when platform-selection code calls `smu_v14_0_2_set_ppt_funcs()`. Later SMU bring-up calls `init_smc_tables`, which initializes VRAM/GTT-backed SMU tables, allocates cached CPU-side metrics/watermark/ECC storage, creates the GPU metrics driver table, allocates `struct smu_14_0_dpm_context`, and then enters common SMU 14 table setup.

Power-play table setup skips SR-IOV VFs, obtains a combo PPT from PMFW via `smu_cmn_get_combo_pptable()`, stores the embedded SMC PPT into `driver_pptable`, and checks platform capability bits. `smu_v14_0_2_check_powerplay_table()` enables GPIO DC control, BACO/MACO platform support, overdrive availability, thermal-controller type, `smu->od_settings`, and the no-fan flag derived from fan-control feature bits.

DPM table setup reads firmware DPM levels for SOCCLK, GFXCLK, UCLK, FCLK, VCLK, DCLK, and DCEFCLK when each DPM feature is enabled; otherwise it falls back to boot values. GFX maximum reporting may be capped to `DriverReportedClocks.GameClockAc`. PCIe levels are assembled from `SkuTable` link data and optionally overridden to stay within platform link-generation and lane-width caps.

Runtime sensor and sysfs reads flow through `smu_v14_0_2_get_smu_metrics_data()`. That refreshes the metrics table through `smu_cmn_get_metrics_table()`, selects fields from `SmuMetrics_t`, applies unit conversions, and handles special average-clock behavior for deep sleep by using pre- or post-DS fields depending on activity thresholds. `read_sensor`, `get_current_clk_freq_by_table`, `get_fan_speed_pwm`, `get_fan_speed_rpm`, and `get_gpu_metrics` all depend on this metrics path.

Overdrive setup fetches the PMFW overdrive table, snapshots boot/user/current copies, computes supported OD feature masks from PPTable limits, and restores user settings by uploading an OD table with the relevant feature-control bits set. `emit_clk_levels` prints DPM and OD sysfs state; `od_edit_dpm_table` validates and stages user edits for GFX clock offset, UCLK min/max, voltage offset, fan curve, acoustic thresholds, fan target temperature, minimum PWM, zero RPM, reset, and commit. Commits upload only changed OD data and update `user_dpm_profile.user_od`.

Power-profile control reads and writes `SMU_TABLE_ACTIVITY_MONITOR_COEFF`, with custom profile parameters split across GFXCLK and FCLK. Compute profile selection disables deep sleep, while other workload selections re-enable it before sending `SMU_MSG_SetWorkloadMask`.

Low-level side paths include an SMU-backed I2C adapter that serializes Linux `i2c_msg` sequences into `SwI2cRequest_t`, BACO/MACO runtime-power-management handling, debug-message mode1 reset, placeholder mode2 reset, MP1 unload state preparation, DF C-state control, and GFX feature enablement for IP 14.0.2.

## Dependencies

This file depends on kernel firmware, PCI, and I2C APIs plus AMDGPU core types from `amdgpu.h`, `amdgpu_smu.h`, ATOM/VBIOS helpers, SMU 14 common helpers, SOC15 register helpers, RAS helpers, and SMU 14.0.2 generated firmware interface headers. Firmware-facing structures and enums come from `smu14_driver_if_v14_0.h`, `smu_v14_0_2_pptable.h`, and `smu_v14_0_2_ppsmc.h`.

It requires common SMU services such as `smu_cmn_get_combo_pptable`, `smu_cmn_update_table`, `smu_cmn_get_metrics_table`, `smu_cmn_send_smc_msg_with_param`, `smu_cmn_feature_is_enabled`, `smu_cmn_feature_set_enabled`, `smu_cmn_print_dpm_clk_levels`, `smu_driver_table_init`, and `smu_driver_table_update_cache_time`. It also calls many `smu_v14_0_*` helpers for firmware loading, SMC table finalization, power init/fini, boot values, memory-pool notification, table addresses, DPM table reads, frequency limits, performance levels, media blocks, BACO, deep sleep, ULV, and IRQ alert control.

## Integration Points

The final registration function integrates this file into the SWSMU polymorphic callback model through `smu->ppt_funcs`. Sysfs and hwmon-like powerplay queries use callbacks such as `read_sensor`, `emit_clk_levels`, `get_power_limit`, fan-speed getters, OD editing, and GPU metrics. Runtime PM integrates through BACO/MACO callbacks and audio-aware runpm behavior. RAS interacts through throttler reporting, ECC table allocation, `amdgpu_ras_intr_triggered()` guards, and I2C assignment for RAS EEPROM.

The I2C path registers `MAX_SMU_I2C_BUSES` adapters with `devm_i2c_add_adapter()` and assigns bus 0 for FRU EEPROM and bus 1 for RAS EEPROM. Power cap and OD operations integrate with the PPTable, the overdrive table uploaded to PMFW, and common SMU messages for default PPT limits. Reset callbacks integrate with the GPU reset framework through mode1/mode2 function pointers.

## Risks

`smu_v14_0_2_is_mode1_reset_supported()` unconditionally returns true and contains a TODO, so reset capability may be over-advertised. `smu_v14_0_2_mode2_reset()` is also a TODO returning success, which can hide missing reset behavior behind a successful callback result.

Overdrive has a high validation burden because user sysfs inputs are mapped into firmware-owned tables. Incorrect `FeatureCtrlMask`, min/max, or fan-mode transitions can leave PMFW with partial or conflicting fan/clock controls. The commit path intentionally compares from `VoltageOffsetPerZoneBoundary` onward and does not cache `FeatureCtrlMask`, so layout changes in `OverDriveTable_t` would need careful review.

Metrics use firmware-specific unit conventions and activity thresholds. Any drift in `SmuMetrics_t` semantics can affect clocks, power, temperatures, throttling, and GPU metrics ABI. The I2C bridge assumes command count and transaction shape fit `MAX_SW_I2C_COMMANDS`; quirks limit common cases, but malformed multi-message sequences remain sensitive to off-by-one mistakes.

SR-IOV, emulation mode, RAS-interrupt state, and runtime PM add conditional paths where normal table setup or sysfs output can be skipped or return busy. PCIe override logic mutates cached link tables and sends per-level overrides, so errors mid-loop can leave a partially overridden firmware state.

## Test and Build Signals

Build coverage should come from compiling the AMDGPU driver with SMU 14.0.2 support and generated headers available. The file depends on exact firmware-interface symbols, so compile failures are likely if PPTable, PPSMC, or metrics definitions drift.

Runtime signals include successful SMU bring-up, `check_fw_version`, DPM-running detection, sane `pp_dpm_*` sysfs clock tables, sensor reads for load/power/temperature/fan/voltage, GPU metrics version 1.3 output, OD range/edit/commit/reset behavior, fan EEPROM access through the registered SMU I2C buses, power-limit reads/writes across default and OD-extended limits, PCIe DPM display, thermal alert registration, and reset-path behavior. Negative tests should exercise unsupported OD features, invalid OD bounds, RAS-triggered sysfs reads, SR-IOV VF setup, and PMFW table upload failures.
